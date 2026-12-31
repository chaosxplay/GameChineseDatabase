# GCDB PostgreSQL 数据库结构（初稿）

- 文档状态：Draft 0.1，供实现前评审
- 适用范围：GCDB 网站自身的游戏资料、ROM 识别元数据、兼容映射和社区维护
- 不包含：ROM 文件存储/分发、公共 API、第三方数据服务或 GMM 刮削功能

本文定义逻辑表、字段类型建议、关系和关键约束。它是数据库设计基线，不是已执行的数据库迁移；正式建表前仍需结合 Django Model、真实样本和 GRNS/GARIS 评审结果校验。

## 1. 全局约定

### 1.1 主键与时间

- 业务实体主键统一使用 UUID（PostgreSQL `uuid`），由应用层或数据库生成。
- 不使用游戏标题、第三方 ID、ROM 文件名或 Hash 作为主键。
- 时间统一使用 `timestamptz`，以 UTC 存储。
- 业务表至少包含 `created_at`、`updated_at`；需要保留历史的资料不得通过覆盖更新来代替修订记录。
- 主要资料表使用 `is_active` 或明确状态字段管理停用；谨慎物理删除被其他资料引用的记录。

### 1.2 字符与枚举

- 名称、标题、备注使用 `text`；短代码使用有长度限制的 `varchar`。
- 语言代码采用 BCP 47 风格，例如 `zh-CN`、`zh-TW`、`en`、`ja`。
- 地区代码采用独立受控字典，不将语言代码和地区代码混用。
- 状态字段优先使用受控字典或 `varchar + CHECK`，便于将来扩展；不要把频繁调整的业务枚举硬编码为难以迁移的数据库 ENUM。

### 1.3 数据来源与正式资料

- 原始来源值、来源证据与网站当前展示值分开保存。
- 导入或整理数据先进入暂存/候选流程，经匹配、冲突检查和必要的人工确认后才进入正式资料。
- 人工确认值不得被普通导入任务静默覆盖。
- 来源许可和展示权利必须单独核验；数据库内部保存不等于获得公开展示或再分发授权。

## 2. 字典与账号

### 2.1 `platform`

| 字段 | 类型 | 约束/说明 |
|---|---|---|
| id | uuid | PK |
| code | varchar(50) | NOT NULL, UNIQUE，稳定代码，如 `fc`、`sfc` |
| name | varchar(120) | NOT NULL |
| manufacturer_name | varchar(160) | 可空 |
| category | varchar(40) | console、handheld、computer、arcade、other |
| release_start_year / release_end_year | smallint | 可空，仅作参考 |
| is_active | boolean | NOT NULL DEFAULT true |
| sort_order | integer | NOT NULL DEFAULT 0 |

平台代码一经使用不随显示语言改变。平台改名只更新展示字段，不改变关联 ID。

### 2.2 `region`、`language`、`genre`

- `region(id uuid PK, code varchar(30) UNIQUE, name varchar(100), is_active boolean)`
- `language(code varchar(20) PK, english_name varchar(100), native_name varchar(100), is_active boolean)`
- `genre(id uuid PK, code varchar(50) UNIQUE, name varchar(100), parent_id uuid NULL FK genre.id, is_active boolean)`

地区、语言、类型均使用字典关联；不要在正式资料中以任意自由文本替代已存在的标准值。

### 2.3 `company`

`company(id uuid PK, name varchar(200) NOT NULL, normalized_name varchar(200), website_url text NULL, country_region_id uuid NULL FK region.id, is_active boolean, created_at timestamptz, updated_at timestamptz)`

公司名称的历史别名如确有检索需要，可另建 `company_name`，不把开发商和发行商分别建成两套公司实体。

### 2.4 账号与角色

账号优先使用 Django 自带认证模型及权限系统。建议通过用户组/权限表达游客、注册用户、普通贡献者、可信贡献者、管理员和超级管理员，不另建与 Django 权限重复的认证体系。

可增加 `user_profile(user_id PK/FK, display_name, contribution_level, created_at, updated_at)` 保存站点扩展资料。角色授予和撤销应保留操作者、时间及原因记录。

## 3. 游戏资料

### 3.1 `game`

| 字段 | 类型 | 约束/说明 |
|---|---|---|
| id | uuid | PK |
| status | varchar(20) | active、merged、hidden 等受控状态 |
| merged_into_id | uuid | NULL，FK game.id；仅 status=merged 时使用 |
| row_version | integer | NOT NULL DEFAULT 1，并发编辑版本 |
| created_at / updated_at | timestamptz | NOT NULL |

游戏本体不绑定单一平台；同一游戏可有多个平台发行版本。被合并的 Game 不物理删除，保留原 ID 和指向目标 Game 的关系。

### 3.2 `game_name`

字段：`id uuid PK`、`game_id uuid FK game`、`language_code varchar(20) FK language`、`script_code varchar(12) NULL`、`origin_region_id uuid NULL FK region`、`name text NOT NULL`、`normalized_name text NOT NULL`、`name_type varchar(30) NOT NULL`、`name_assignment_method varchar(30) NOT NULL`、`inherited_from_series_name_id uuid NULL FK series_name`、`is_preferred boolean NOT NULL DEFAULT false`、`verification_status varchar(24) NOT NULL`、`source_id uuid NULL FK data_source`、`evidence_url text NULL`、时间字段。

- `name_type` 记录名称的来源/性质：official、regional_official、community、historical、transliteration、fan_translation、gcdb_standardized 等；它不决定名称是否为 GCDB 标准名称。`name_assignment_method` 单独记录名称确定方式，例如 direct_source、series_inherited、gcdb_rule，避免把外部名称性质与 GCDB 的命名方法混为一谈。
- 当 GameName 依据系列官方中文名称继承时，`name_assignment_method=series_inherited`，`name_type=gcdb_standardized`；这表示 GCDB 采用了系列名称作为该 Game 的标准命名依据，不代表该单作发行时已有官方中文译名。
- `inherited_from_series_name_id` 可空，外键指向作为命名依据的 `series_name.id`；仅当 `name_assignment_method=series_inherited` 时必填，其他情况必须为空。该字段只用于 GameName，不用于 SeriesName。
- 系列官方译名继承规则：当 Game 没有可核实的该文字体系官方中文译名，而其明确所属的 Series 已有可靠证据支持的官方中文标准名称时，可将系列名称作为该 Game 中文标准名称的命名基础。单作有独立副标题或作品专属名称时必须保留，不得将所有成员作品直接命名为系列名称本身。
- 继承只适用于明确的 GameSeries 关系。一个 Game 关联多个 Series 时，必须由编辑者确认继承来源；分支系列优先使用其自身 SeriesName，不自动从主系列继承。若后来确认单作自身的官方中文译名，应以单作译名为准；原继承名称如仍有实际使用价值，可转为中文别名。
- 系列名称变更不得静默批量覆盖成员 GameName；应查询 `inherited_from_series_name_id` 找出受影响记录，逐项评估并生成修订历史。
- `verification_status`：unverified、source_declared、verified、rejected。
- `origin_region_id` 表示名称来源地区或原始适用市场，不代表该名称只能在该地区使用。
- `inherited_from_series_name_id` 与 `name_assignment_method` 必须一致：`series_inherited` 时非空，否则为空；建议通过 CHECK 约束或应用层校验落实。该外键使用 RESTRICT，避免删除仍被 GameName 引用的系列名称。 应用层还必须验证该 SeriesName 所属 Series 与该 Game 存在有效 GameSeries 关联；仅有 SeriesName 外键不足以证明该系列是此 Game 的合法继承来源。
- 对中文名称，`is_preferred=true` 表示 GCDB 中文标准名称；每个 Game 的每种中文文字体系（script_code）最多一个，不因 zh-CN、zh-TW 等地区语言标签不同而重复设置；同一文字体系下其他地区的官方译名作为 regional_official 中文别名保存。标准名称优先采用有可靠证据的官方中文译名；没有官方中文译名时，再依据项目命名规则和可核验资料确定。
- 除中文标准名称以外的所有中文译名统一作为中文别名，一个游戏可以有多个中文别名，不限制同一语言、文字体系或地区。中文别名均参与站内搜索和详情页名称展示，但默认列表及详情页标题展示标准名称。
- 不同地区存在不同官方中文译名时，选定一个作为 GCDB 默认标准名称；其他地区官方译名仍作为中文别名保存，并通过 `name_type=regional_official`、`origin_region_id`、来源及证据保留其官方性质和地区信息。
- 因此，中文别名的角色与名称的来源/性质是两个维度：某个名称可以是“中文别名”，同时具有官方地区译名、民间译名或历史译名等来源性质。别名不会自动取代标准名称。
- 同一 Game、语言/文字体系下，相同 `normalized_name` 只保留一条 `game_name` 记录，不因 `name_type`、`is_preferred`、来源或地区不同而重复创建；同一名称在不同地区的使用情况通过 GameNameUsage 记录，多个独立来源证据通过 SourceAssertion 记录。
- 中文标准名称使用部分唯一索引按 `(game_id, script_code)` 限制：每个 Game 的 Hans 和 Hant 各最多一个标准名称，不因 `zh-CN`、`zh-TW` 等地区语言标签不同而重复设置；同一文字体系下其他地区的官方译名作为 `regional_official` 中文别名保存。非中文名称仍按 `(game_id, language_code, script_code)` 限制首选名称。
- `normalized_name` 只用于搜索，不得覆盖原始 `name`；其规范化过程必须保留 script_code 所表达的文字体系，不得将简繁转换结果作为跨脚本名称去重键。
- 简繁转换变体属于搜索派生值，可在查询时生成或由可重建的搜索索引保存；必须能追溯到原始 GameName/SeriesName 和转换方式，不得写回 `name`、`normalized_name` 或改变名称实体身份。
- 搜索索引应分别覆盖原始名称、同脚本规范化名称及跨脚本转换候选；搜索结果需要保留匹配类型和命中的原始名称记录。地区使用记录用于候选排序或用户主动筛选，不作为名称唯一约束。

### 3.2.1 `game_name_usage`

一个名称可在多个地区、社群或历史时期使用；名称本身与使用范围分开建模。建议字段：`id uuid PK`、`game_name_id uuid FK game_name`、`region_id uuid NULL FK region`、`usage_type varchar(24) NOT NULL`、`prevalence varchar(24) NOT NULL`、`valid_from date NULL`、`valid_to date NULL`、`usage_note text NULL`、`source_id uuid NULL FK data_source`、`evidence_url text NULL`、`verification_status varchar(24) NOT NULL`、时间字段。

- `usage_type`：official_market、community、media、historical、other。
- `prevalence`：widespread、common、limited、uncertain。
- `region_id` 为空表示地区未限定或尚未确认，不代表全球通用。
- 一个 GameName 可关联多条 GameNameUsage，记录不同地区的普及程度、使用时期和证据。
- 例如“格斗三人组”作为 zh-CN alias，可通过 GameNameUsage 记录其在中国大陆（CN）的 community 使用情况；普及程度应根据多项证据评估，不能仅凭单条来源自动认定为 widespread。

### 3.2.2 `series`、`series_name` 与 `series_name_usage`

`series` 表示独立的游戏系列实体：`id uuid PK`、`canonical_id varchar(120) UNIQUE`、`status varchar(20) NOT NULL`、`merged_into_id uuid NULL FK series`、`row_version integer NOT NULL DEFAULT 1`、时间字段。系列合并应保留源 ID 和历史记录，不物理删除。

`series_name` 的字段与 `game_name` 对齐：`id uuid PK`、`series_id uuid FK series`、`language_code varchar(20) FK language`、`script_code varchar(12) NULL`、`origin_region_id uuid NULL FK region`、`name text NOT NULL`、`normalized_name text NOT NULL`、`name_type varchar(30) NOT NULL`、`is_preferred boolean NOT NULL DEFAULT false`、`verification_status varchar(24) NOT NULL`、`source_id uuid NULL FK data_source`、`evidence_url text NULL`、时间字段。

- `name_type`、`verification_status`、`origin_region_id` 和证据语义与 `game_name` 相同。
- 中文标准名称按 Series + script_code 唯一：每个系列的 Hans、Hant 各最多一个标准名称；地区语言标签不同不能绕过该约束。非中文首选名称按 Series + language_code + script_code 唯一。
- 除系列中文标准名称以外的中文译名均作为系列中文别名，可有多条；地区官方译名保留 `regional_official` 性质、来源地区和证据。
- 同一 Series、同一语言/文字体系下，相同 `normalized_name` 只保留一条 `series_name` 记录，不因 `name_type`、`is_preferred`、来源或地区不同而重复创建；多地区使用由 SeriesNameUsage 表达，多来源证据由 SourceAssertion 表达。
- 系列名称与单款游戏名称属于不同实体；即使文本相同，也分别保存。不同系列之间允许出现相同名称，不建立全局名称唯一约束。

`series_name_usage` 与 `game_name_usage` 字段语义一致：`id uuid PK`、`series_name_id uuid FK series_name`、`region_id uuid NULL FK region`、`usage_type varchar(24) NOT NULL`、`prevalence varchar(24) NOT NULL`、`valid_from date NULL`、`valid_to date NULL`、`usage_note text NULL`、`source_id uuid NULL FK data_source`、`evidence_url text NULL`、`verification_status varchar(24) NOT NULL`、时间字段。地区、使用时期、普及程度和证据独立记录，不因同名别名在多地区使用而重复创建 SeriesName。

### 3.2.3 `game_series`

Game 与 Series 使用显式关联表，避免在 Game 上设置单一 `series_id`：`id uuid PK`、`game_id uuid FK game`、`series_id uuid FK series`、`membership_type varchar(24) NOT NULL`、`sort_order integer NULL`、`notes text NULL`、`source_id uuid NULL FK data_source`、`verification_status varchar(24) NOT NULL`、时间字段。

`membership_type` 可包括 mainline、spin_off、crossover、related、other。唯一约束建议为 `(game_id, series_id, membership_type)`。关联关系需有证据；一个 Game 可按实际情况关联多个 Series。系列成员关系不等同于游戏之间的续作/前传关系。

### 3.2.4 中文默认展示优先级

默认中文名称选择遵循 Hans（简体）优先于 Hant（繁体）：先选择对应实体的简体标准名称；不存在时再回退到繁体标准名称。适用于 Game 和 Series 的列表、详情标题和搜索结果默认展示。此规则不改变简繁各自独立的标准名称、唯一约束、名称性质或证据，也不删除繁体名称；用户明确选择繁体显示时应尊重其选择。该优先级不影响英文、日文等其他语言名称。

### 3.3 `game_description`

多语言简介独立存储：`id uuid PK`、`game_id uuid FK`、`language_code varchar(20) FK`、`description text`、`source_id uuid NULL FK`、`verification_status varchar(24)`、`row_version integer`、时间字段。

唯一约束：`(game_id, language_code)`。若未来需要地区版简介，再增加 region_id 并调整唯一约束。简介必须记录来源及版权/许可状态，不能因为是文本字段就忽略授权。

### 3.4 `game_release`

字段：`id uuid PK`、`game_id uuid FK`、`platform_id uuid FK`、`region_id uuid NULL FK`、`release_date date NULL`、`release_year smallint NULL`、`edition varchar(160) NULL`、`version varchar(100) NULL`、`release_title text NULL`、`catalog_number varchar(120) NULL`、`source_id uuid NULL FK`、`verification_status varchar(24)`、`row_version integer`、时间字段。

发行日期未知时允许为空；年份与日期冲突时应进入资料校验。发行版本的唯一性不能只依赖标题，需结合 Game、平台、地区、版本/产品编号和人工判断。

### 3.5 游戏关系、公司与类型关系

游戏之间的续作、前传、重制、复刻、移植、合集收录等关系使用独立关系表，不通过标题或简介中的自由文本表达：

- `game_relation(id uuid PK, source_game_id uuid FK game, target_game_id uuid FK game, relation_type varchar(30), notes text NULL, source_id uuid NULL FK data_source, verification_status varchar(24), created_at timestamptz, updated_at timestamptz)`
- source_game_id 与 target_game_id 不得相同；同一方向的同类关系不得重复。对称关系（如合集收录）应由应用层统一方向或明确使用双向关系规则。
- 关系类型至少预留 sequel、prequel、remake、remaster、port、compilation、spin_off、related。

公司与类型关系：

- `game_company(game_id FK, company_id FK, role varchar(20), credited_name varchar(200) NULL, source_id uuid NULL FK, PRIMARY KEY(game_id, company_id, role))`
- `game_release_company(game_release_id FK, company_id FK, role varchar(20), credited_name varchar(200) NULL, source_id uuid NULL FK, PRIMARY KEY(game_release_id, company_id, role))`
- `game_genre(game_id FK, genre_id FK, source_id uuid NULL FK, PRIMARY KEY(game_id, genre_id))`

`role` 至少区分 developer、publisher；如需发行版本级别署名，优先使用 `game_release_company`。

## 13. ROM 识别资料

### 4.1 `rom_record`

ROMRecord 只代表可识别的发行内容或 ROM 项目，不代表文件本身，也不保存 ROM 二进制。

字段：`id uuid PK`、`game_release_id uuid NULL FK game_release`、`platform_id uuid FK platform`、`rom_kind varchar(24) NOT NULL`、`region_id uuid NULL FK region`、`revision varchar(100) NULL`、`edition varchar(120) NULL`、`standard_code varchar(20) NULL`、`standard_version varchar(30) NULL`、`verification_status varchar(24)`、`notes text NULL`、时间字段。

- `rom_kind`：cartridge、disc、multi_file、bios、other。
- 普通卡带/光盘命名按 GRNS；街机 Set 由独立的 `arcade_rom_set` 表达，避免把街机命名空间塞进普通 ROM 记录。
- `game_release_id` 可空，表示尚未确认归属；不得因匹配不确定而强行关联。

### 4.2 `rom_name`

字段：`id uuid PK`、`rom_record_id uuid FK rom_record`、`name text NOT NULL`、`normalized_name text NOT NULL`、`name_type varchar(24) NOT NULL`、`source_id uuid NULL FK data_source`、`source_version varchar(100) NULL`、`is_preferred boolean DEFAULT false`、`evidence_url text NULL`、时间字段。

`name_type`：original、gcdb_standard、no_intro、redump、alias。街机 Set 名称使用独立表，不使用 mame_set/fbneo_set 值混存于此。

每个 ROMRecord 最多一个首选 GCDB 规范名称；外部名称保留其来源命名空间和版本。

### 4.3 `rom_hash`

字段：`id uuid PK`、`rom_record_id uuid FK rom_record`、`algorithm varchar(16) NOT NULL`、`hash_value varchar(128) NOT NULL`、`scope varchar(40) NOT NULL`、`source_id uuid NULL FK data_source`、`source_version varchar(100) NULL`、`verification_status varchar(24) NOT NULL`、`verified_at timestamptz NULL`。

- algorithm：crc32、md5、sha1、sha256 等。
- scope 描述校验值适用对象，例如完整镜像、指定数据轨道或文件组件。
- 唯一约束建议为 `(rom_record_id, algorithm, hash_value, scope)`。
- Hash 不作为 Game、GameRelease 或 ROMRecord 主键，也不拼接到名称中。

## 5. 街机识别与兼容映射

### 5.1 `emulator`、`emulator_version` 与 `dat_definition`

- `emulator(id uuid PK, code varchar(50) UNIQUE, name varchar(120), project_url text NULL)`
- `emulator_version(id uuid PK, emulator_id uuid FK, version varchar(80), released_at date NULL, UNIQUE(emulator_id, version))`
- `dat_definition(id uuid PK, emulator_version_id uuid FK, dat_name varchar(160), dat_version varchar(100) NULL, dat_date date NULL, source_url text NULL, checksum varchar(128) NULL, UNIQUE(emulator_version_id, dat_name, dat_version))`

MAME、FBNeo 和其他项目分别建立 emulator 命名空间。DAT 的版本或日期未知时允许为空，但必须尽可能保留来源证据。

### 5.2 `arcade_machine`

街机机器/游戏条目：`id uuid PK`、`game_id uuid NULL FK game`、`platform_id uuid FK platform`、`machine_title text NULL`、`notes text NULL`、时间字段。

一个 Game 可以关联多个机器条目；机器条目尚未确认对应 Game 时允许 game_id 为空。

### 5.3 `arcade_rom_set`

字段：`id uuid PK`、`dat_definition_id uuid FK dat_definition`、`short_name varchar(120) NOT NULL`、`arcade_machine_id uuid NULL FK arcade_machine`、`set_role varchar(24) NOT NULL`、`parent_set_id uuid NULL FK arcade_rom_set`、`description text NULL`、`verification_status varchar(24)`、时间字段。

- `set_role`：standalone、parent、clone、bios、device、other。
- 唯一约束：`(dat_definition_id, short_name)`。
- Set 短名称逐字保存；同名短名称在不同 DAT/项目下是不同记录。
- Parent/Clone 关系仅在同一 DAT 命名空间内建立；跨 DAT 的关系需要独立证据映射，不得直接复用外键。

### 5.4 `arcade_set_dependency`

字段：`id uuid PK`、`rom_set_id uuid FK arcade_rom_set`、`dependency_set_id uuid FK arcade_rom_set`、`dependency_type varchar(24)`、`requirement varchar(20)`、`source_id uuid NULL FK data_source`、`notes text NULL`。

- dependency_type：bios、device、shared_rom、other。
- requirement：required、optional、conditional、unknown。
- 禁止自身依赖；同一关系不得重复。
- 依赖必须在相同 DAT 命名空间内，除非另有显式跨来源映射模型。

### 5.5 `compatibility_mapping`

兼容映射可指向普通 ROMRecord 或街机 ROMSet，二者必须且只能指定一个目标：

字段：`id uuid PK`、`rom_record_id uuid NULL FK rom_record`、`arcade_rom_set_id uuid NULL FK arcade_rom_set`、`emulator_version_id uuid FK emulator_version`、`dat_definition_id uuid NULL FK dat_definition`、`compatibility_status varchar(24) NOT NULL`、`version_scope varchar(160) NULL`、`evidence text NULL`、`source_id uuid NULL FK data_source`、`verified_at timestamptz NULL`、时间字段。

- CHECK：rom_record_id 与 arcade_rom_set_id 必须恰好一个非空。
- compatibility_status：confirmed、source_declared、deprecated、unknown、conflict。
- 若目标是街机 ROMSet，dat_definition_id 应与该 Set 的 DAT 定义一致。
- 映射必须绑定具体模拟器版本；不允许将某版本结论无条件推广到所有版本。
- 同一目标、模拟器版本和 DAT 范围应有唯一约束，避免重复冲突记录。

## 6. 来源、证据与媒体

### 6.1 `data_source`

字段：`id uuid PK`、`code varchar(60) UNIQUE`、`name varchar(160)`、`website_url text NULL`、`terms_url text NULL`、`license_name varchar(160) NULL`、`license_url text NULL`、`usage_status varchar(24)`、`attribution_required boolean`、`notes text NULL`、时间字段。

usage_status 至少区分 pending_review、allowed、restricted、prohibited、unknown。来源许可发生变化时应保留历史，不仅覆盖当前字段。

### 6.2 `source_assertion`

通用字段级证据：`id uuid PK`、`entity_type varchar(40)`、`entity_id uuid`、`field_name varchar(80)`、`asserted_value jsonb`、`source_id uuid FK data_source`、`source_record_id varchar(200) NULL`、`source_url text NULL`、`source_version varchar(120) NULL`、`retrieved_at timestamptz NULL`、`verification_status varchar(24)`、`notes text NULL`。

由于该表使用多态目标，数据库无法对 entity_id 建立普通外键；应用层必须验证目标存在，并在删除/合并时同步维护。名称类目标至少应支持 game_name、series_name、game_name_usage、series_name_usage。一个 GameName 或 SeriesName 可以关联多条 SourceAssertion，以保存多个独立来源对同一名称或其属性的证据；不得为了增加来源而复制名称实体。对核心关系或高频查询字段，应优先使用明确外键表而非全部依赖 JSONB。

### 6.3 `game_media`

字段：`id uuid PK`、`game_id uuid NULL FK game`、`game_release_id uuid NULL FK game_release`、`media_type varchar(20) NOT NULL`、`storage_key text NOT NULL`、`source_id uuid NULL FK data_source`、`source_url text NULL`、`rights_status varchar(24) NOT NULL`、`credit text NULL`、`alt_text text NULL`、`is_visible boolean DEFAULT true`、时间字段。

- media_type：cover、screenshot。
- game_id 与 game_release_id 必须至少有一个；若二者同时存在，发行版本必须属于该 Game。
- rights_status：owned、licensed、permitted、link_only、pending_review、restricted、removed。
- 图片隐藏或下架时保留必要的权利处理记录；不得把图片文件本身提交进代码仓库。

## 7. 社区贡献、审核与审计

### 7.1 `edit_suggestion`

字段：`id uuid PK`、`target_type varchar(40)`、`target_id uuid`、`field_name varchar(80)`、`current_value jsonb NULL`、`proposed_value jsonb`、`reason text`、`source_id uuid NULL FK data_source`、`evidence_url text NULL`、`submitted_by_id`、`status varchar(24)`、`reviewed_by_id NULL`、`reviewed_at timestamptz NULL`、`review_note text NULL`、`created_at timestamptz`、`updated_at timestamptz`。

状态：pending、discussion、accepted、rejected、duplicate、unverifiable。建议关联讨论记录和被采纳的 EditRevision。

### 7.2 `edit_revision`

每次正式修改一条记录：`id uuid PK`、`target_type varchar(40)`、`target_id uuid`、`field_name varchar(80)`、`old_value jsonb NULL`、`new_value jsonb NULL`、`changed_by_id`、`changed_at timestamptz`、`reason text`、`source_id uuid NULL FK data_source`、`suggestion_id uuid NULL FK edit_suggestion`、`reviewed_by_id NULL`、`review_note text NULL`、`revision_group uuid`。

多字段事务可共享 revision_group。回滚必须生成新的反向修订，不删除或改写原修订。高风险操作（Game 合并/拆分、平台归属、发行版本重构、首选名称争议、标准版本、街机 Set/依赖/兼容范围）必须进入审核流程。

多态 target 同样需要应用层验证；涉及 Game 合并或拆分时，应记录关系变更和完整前后快照，不能只记一个字段值。

### 7.3 讨论与管理审计

- `contribution_comment(id uuid PK, suggestion_id uuid FK edit_suggestion, author_id, body text, created_at timestamptz, updated_at timestamptz)`：保存纠错建议下的讨论。评论不能直接修改正式资料；删除或隐藏评论需保留管理审计。
- `audit_log(id uuid PK, actor_id NULL, action varchar(80), target_type varchar(40), target_id uuid NULL, before_data jsonb NULL, after_data jsonb NULL, reason text NULL, ip_hash varchar(128) NULL, created_at timestamptz)`：记录角色变更、审核、冻结、合并/拆分、媒体下架等管理动作。避免记录密码、令牌或不必要的个人敏感信息。
- audit_log 应限制普通用户读取和修改；保留期限由安全、隐私和运营政策确定。

### 7.4 并发与审计

- 关键可编辑实体使用 `row_version integer` 做乐观锁。
- 更新时以旧 row_version 为条件；更新成功后递增。
- 审核、角色授予、资料冻结、媒体下架等管理动作应另记不可由普通贡献者修改的审计日志。
- 认证、授权、审核状态必须由服务端检查，不能信任前端传入的操作者或审核结果。

## 8. 关键索引与约束清单

1. 所有外键建立索引，特别是 GameName、SeriesName、GameSeries、GameRelease、ROMRecord、CompatibilityMapping 的反向查询。
2. `game_name(normalized_name)`、`series_name(normalized_name)`、`rom_name(normalized_name)` 建立适合大小写/规范化查询的索引；可评估 PostgreSQL trigram。GameName/SeriesName 的实体内名称去重约束不得包含 `name_type` 或来源字段。
3. `game_name_usage(game_name_id, region_id)`、`series_name_usage(series_name_id, region_id)` 建立索引；按地区筛选别名时使用对应关联表。
4. 中文标准名称按 Game/Series + 文字体系唯一（Hans、Hant 各最多一个）；非中文首选名称按 Game/Series + 语言 + 文字体系唯一。
5. 每个 ROMRecord 最多一个 GCDB 首选规范名称。
6. `arcade_rom_set(dat_definition_id, short_name)` 唯一。
7. Parent Set 不得指向自身，且必须属于相同 DAT 定义。
8. 兼容映射的普通 ROM 与街机 Set 目标恰好一个非空。
9. GameMedia 至少关联 Game 或 GameRelease；二者同时存在时必须归属一致。
10. 日期、年份、Hash 格式、状态枚举和必填证据按字段规则校验。
11. GameRelation 禁止自关联，并对 source_game_id、target_game_id 建立索引。
12. ContributionComment 按 suggestion_id、created_at 建立索引；AuditLog 按 target_type、target_id、created_at 及 actor_id 建立索引。
13. 对高频搜索字段建立组合索引前，先用实际查询和数据量验证，不提前过度索引。

### 8.1 搜索匹配与结果排序规则

搜索候选按以下层级产生：原文精确匹配、同文字体系规范化匹配、跨文字体系转换匹配、同文字体系模糊匹配、跨文字体系模糊匹配。跨脚本转换只扩展召回，不覆盖原始名称或文字体系，不参与名称去重和实体合并。

同一匹配层级内，可综合名称角色、名称来源性质、核验状态、证据可靠程度、地区使用记录及普及程度排序。用户明确选择地区时，相关地区使用记录提高候选优先级；未选择地区时不得根据 IP 或推测所在地排除其他候选。默认显示名称仍遵循 Hans 优先，但该规则不改变匹配层级，也不隐藏 Hant 名称。

结果必须区分 Game 与 Series，展示命中的名称及匹配方式。SeriesName 不自动成为成员 Game 的 GameName；系列继承名称应标记继承来源。系列和成员游戏名称相同时，保留独立结果，不合并实体。

验收样本至少包括：简体“快打旋风”与繁体“快打旋風”对应不同系列的地区歧义；“魂斗罗”同时命中 Series 与初代 Game；“太空战士”作为系列历史别名不得自动传播到成员 Game；“洛克人”同时命中 Series 与系列继承名称的 Game。

上述规则定义匹配层级和语义，不预设固定权重分值。PostgreSQL 全文检索、trigram 和派生转换索引应依据真实数据量、查询日志及性能测试选择。

## 9. 删除、合并与保留策略

- Game、Platform、Company、ROMRecord、ROMSet 等被引用实体优先停用或标记状态，不直接级联删除。
- Game 合并保留源 Game ID，设置 merged 状态和 merged_into_id，并记录所有名称、发行、媒体、ROM 和贡献历史的迁移关系。
- Game 拆分创建新的 Game ID，明确每条发行及关联记录归属，并生成完整修订记录。
- 资料纠错不等于删除历史；用户账号注销、个人信息删除和贡献历史保留之间的边界应由隐私政策明确。
- 物理清理仅用于无引用的临时数据或依法必须删除的内容，并记录处理依据。

## 10. 首期实施顺序

1. 字典：Platform、Region、Language、Genre、Company。
2. 游戏与系列：Game、GameName、GameNameUsage、Series、SeriesName、SeriesNameUsage、GameSeries、GameDescription、GameRelease、公司/类型关系。
3. 来源：DataSource、SourceAssertion。
4. 社区：EditSuggestion、EditRevision、字段级权限和审核。
5. ROM：ROMRecord、ROMName、ROMHash。
6. 街机：Emulator、EmulatorVersion、DatDefinition、ArcadeMachine、ArcadeRomSet、依赖关系。
7. 兼容与媒体：CompatibilityMapping、GameMedia。
8. 搜索索引、审计、性能和数据质量任务。

建议先实现游戏资料与社区修订的最小闭环，再扩展 ROM/街机数据；但在模型设计上从一开始就保留稳定关联，不要事后把 ROM 文件名或 DAT 短名称当作主键。

## 11. 正式迁移前必须验证

- Game 与 GameRelease 的拆分/重制/合集/多平台案例。
- 同一语言跨地区首选名称规则。
- 多碟、多文件和补丁的 ROMRecord 粒度。
- MAME、FBNeo 不同 DAT 版本下的 Set、Parent/Clone 和 BIOS/Device 依赖。
- 同一兼容目标在不同模拟器版本下的并存记录。
- 社区字段级权限、高风险审核、并发编辑和回滚。
- 第三方文字与图片的授权、署名、隐藏和撤回流程。

在上述验证完成前，本文件保持 Draft，不应直接视为不可变的正式 Schema。
