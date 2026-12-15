# 基于SpringBoot+Vue的会员储值与积分营销系统

**项目编号** `NEW-029`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-029，基于SpringBoot+Vue的会员储值与积分营销系统」。具体材料以回复为准。

## 项目简介

建立统一的会员账户体系，储值、消费、积分、等级、优惠券联动，支持充值赠送规则、积分兑换、等级权益与沉睡会员唤醒。

门店做会员储值，充多少送多少、积分怎么兑、等级怎么升，全靠收银系统里几张表。顾客换手机号就找不到余额，营销活动也无法针对不同等级差异化。

#### 适用角色

- **会员**　充值、查看余额与积分、兑换、查看等级权益。
- **门店店员**　开卡、充值、核销券、查询。
- **运营**　等级规则、积分规则、活动配置。
- **财务**　储值对账、赠送金额成本核算。

#### 核心功能

**储值账户**

- **充值**　按档位赠送，赠送金额单列。
- **消费扣款**　先扣赠送再扣本金。
- **退款**　按比例退回本金与赠送。
- **对账**　按日汇总充值、消费、余额。

**等级与积分**

- **等级规则**　按累计消费升级，享折扣。
- **积分获取**　消费 1 元 1 分，活动加倍。
- **积分兑换**　换券或实物，扣减即时生效。

- **沉睡唤醒**　90 天未消费自动发券。

#### 业务流程与规则

**核心业务流程**

顾客注册会员，生成唯一会员号并绑定手机。消费时优先扣赠送金额，再扣本金。消费获得积分，积分可兑换商品或券。累计消费升级，享受对应折扣与权益。长期未消费自动进入沉睡名单，推送唤醒券。

**关键业务规则**

- **赠送金额不可提现，退款时按本金**　赠送比例退回。
- 消费扣款顺序固定为赠送余额优先。
- 储值余额不足时不允许部分扣款，需先充值。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **会员**　相关记录包括会员号、手机号、昵称、等级、累计消费、可用积分、正常、冻结。
- **储值账户**　相关记录包括会员、本金余额、赠送余额、累计充值。
- **充值规则**　相关记录包括充值金额、赠送金额、最低等级要求、启用、停用。
- **账户流水**　相关记录包括会员、充值、消费、赠送、退款、调整、本金变动、赠送变动、变动后余额。
- **积分兑换**　相关记录包括会员、兑换项、消耗积分、待发放、已发放、兑换时间。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用会员、储值账户、充值规则定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-029/10.jpg)

### 功能要点

- 储值账户

- 等级与积分

- 营销

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-029」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
