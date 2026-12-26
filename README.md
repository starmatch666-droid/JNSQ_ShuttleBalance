# JNSQ_ShuttleBalance

面向 **KSP 1.12.5 + JNSQ (2.7×)** 航天飞机玩法的自用 ModuleManager 平衡与增强补丁集。

## 包含补丁
- **`ShuttleJNSQPatch.cfg`**：
  - 针对 JNSQ 2.7× 轨道 Δv 需求微调 `SSME`、`omsEngine`、`restock-srb-anvil-1`、`PC_5Seg_RSRM` 等发动机/固推性能。
  - 允许 SOCK `OV-100` 前/中/后机身表面贴附（`allowSrfAttach = 1`），方便挂载外储箱分离器。
  - 强化固推分离系统：`benjee10_SLS_BOLE_sepMotor` / `sepMotor1` 推力与 `SolidFuel` 翻倍；固推尾部 `Benjee10_SLS_boosterSepMotor` 提升至 `120 kN / 16 SolidFuel`（单根双机合计 `240 kN` 压制摆尾）；顶部 `PC_Nose` 调整至 `90 kN / 18 SolidFuel`（2.1m TweakScale `×1.4` 后为 `126 kN / 25.2`，与底部同步燃烧 ~1.3–1.5s）；歧管液压分离器 `radialDecoupler1-2` 弹射力提升至 `1200`。
  - 将 `benjee10_shuttle_midFuselage` 内置燃料电池改为真实液氢/液氧（`LqdHydrogen` / `Oxidizer`，`FlowMode = NO_FLOW`，输出 `1.5 EC/s`），并对内置低温罐设置零蒸发/零冷却耗电（模拟航天飞机 PRSD 专罐）。
  - 为原版大型固推（`Clydesdale`、`Thoroughbred`、`Pollux`、`MassiveBooster`）添加 B9PartSwitch **`推力曲线`** 切换器：支持 `平直推力 (原版)`、`STS 真实曲线 (Max-Q 凹谷)`、`线性递减 66% (Drop 66%)`、`线性递减 50% (Drop 50%)` 四种模式，默认保持原版平直以兼容既有飞船。
- **`zz_ShuttleCustomEngines.cfg`**：
  - 克隆 `SSME_RS25_LH2`（基于原版 Vector 外形，适配液氢氧 LH2/O 与真实 RS-25D 参数，保留原版 `10.5°` 矢量摆角，并将 `gimbalResponseSpeed` 提升至 `25` 还原高速液压 TVC、消除 SRB 分离后偏航振铃）。
  - 克隆 `AJ10_190_Mono`（基于 `benjee10_AJ10_v2` 外形，使用单组元 `MonoPropellant` 的 OMS 引擎）。

> 说明：原 `zz_OV100_Reviva_DE_MAS.cfg` 已升级并独立拆分至 **[OV100_MEDS_MAS_IVA](../OV100_MEDS_MAS_IVA)** 仓库，避免重复补丁冲突。

## 依赖
- ModuleManager
- Shuttle Orbiter Construction Kit (`Benjee10_shuttleOrbiter`)
- （可选）Waterfall（复用 `SSME` 的 `engineID` 羽流效果）

## 安装
将 `GameData/JNSQ_ShuttleBalance` 复制到 KSP 安装目录的 `GameData/` 下即可。

## 许可证
[STARM Noncommercial License 1.0](LICENSE)。第三方 mod 资产及原始部件保留其原有许可证。
