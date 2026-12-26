# JNSQ_ShuttleBalance

面向 **KSP 1.12.5 + JNSQ (2.7×)** 航天飞机玩法的自用 ModuleManager 平衡与增强补丁集。

## 包含补丁
- **`ShuttleJNSQPatch.cfg`**：
  - 针对 JNSQ 2.7× 轨道 Δv 需求微调 `SSME`、`omsEngine`、`restock-srb-anvil-1`、`PC_5Seg_RSRM` 等发动机/固推性能。
  - 允许 SOCK `OV-100` 前/中/后机身表面贴附（`allowSrfAttach = 1`），方便挂载外储箱分离器。
  - 强化固推分离系统：`benjee10_SLS_BOLE_sepMotor` / `sepMotor1` 推力与 `SolidFuel` 翻倍；固推尾部 `Benjee10_SLS_boosterSepMotor` 提升至 `120 kN / 16 SolidFuel`（单根双机合计 `240 kN` 压制摆尾）；顶部 `PC_Nose` 调整至 `90 kN / 18 SolidFuel`（2.1m TweakScale `×1.4` 后为 `126 kN / 25.2`，与底部同步燃烧 ~1.3–1.5s）；歧管液压分离器 `radialDecoupler1-2` 弹射力提升至 `1200`。
  - 为原版大型固推（`Clydesdale`、`Thoroughbred`、`Pollux`、`MassiveBooster`）添加 B9PartSwitch **`推力曲线`** 切换器：支持 `平直推力 (原版)`、`STS 真实曲线 (Max-Q 凹谷)`、`线性递减 66% (Drop 66%)`、`线性递减 50% (Drop 50%)` 四种模式，默认保持原版平直以兼容既有飞船。
  - JNSQ 2.7× 隔热瓦强化：将 `benjee10_shuttle_deltaWing` / `elevon1` / `elevon2` / `bodyFlap` / `rudder` 提升至 `maxTemp = 2700 K / skinMaxTemp = 3100 K`。
  - 轨道器电力与续航强化：前机身电池 `150 → 600 EC`、中段货舱 `10 → 400 EC`，并将货舱 LFO 燃料电池优化为 `0.0000225 LF + 0.0000275 Ox → 1.5 EC/s`（满载可支撑约 37 坎星日）。
- **`zz_ShuttleCustomEngines.cfg`**：
  - 克隆 `SSME_RS25_LH2`（基于原版 Vector 外形，适配液氢氧 LH2/O 与真实 RS-25D 参数，保留原版 `10.5°` 矢量摆角，并将 `gimbalResponseSpeed` 提升至 `25` 还原高速液压 TVC、消除 SRB 分离后偏航振铃）。
  - 克隆 `AJ10_190_Mono`（基于 `benjee10_AJ10_v2` 外形，使用单组元 `MonoPropellant` 的 OMS 引擎）。
- **`zz_MJ_AR202_ProbeCore.cfg`**：
  - 将 `MechJeb 2 (AR202)` 径向控制器（`mumech_MJ2_AR202`）升级为全功能紧凑型无人核心（3 级 SAS、2.5 kN·m 三轴动量轮、内置 CommNet 天线、休眠模式、`100 EC` 电池），方便直接贴在航天飞机载荷/空间站舱段上使用。
- **`zz_HT2_Camera_MAS_HullCam.cfg`**：
  - 为 HabTech2 `IP-2 外部摄像头 & 照明组件`（`ht2_cameraMast`）补全 `MASCamera`、`JSIExternalCameraSelector` 与 `MuMechModuleHullCameraZoom`，与 `NeptuneCamera` 画中画小窗完美共存，实现座舱 MFD 投屏（随云台联动）与 HullCameraVDS 切换变焦。

> 说明：原 `zz_OV100_Reviva_DE_MAS.cfg` 已升级并独立拆分至 **[OV100_MEDS_MAS_IVA](../OV100_MEDS_MAS_IVA)** 仓库，避免重复补丁冲突。

## 依赖
- ModuleManager
- Shuttle Orbiter Construction Kit (`Benjee10_shuttleOrbiter`)
- （可选）Waterfall（复用 `SSME` 的 `engineID` 羽流效果）

## 安装
将 `GameData/JNSQ_ShuttleBalance` 复制到 KSP 安装目录的 `GameData/` 下即可。

## 许可证
[STARM Noncommercial License 1.0](LICENSE)。第三方 mod 资产及原始部件保留其原有许可证。
