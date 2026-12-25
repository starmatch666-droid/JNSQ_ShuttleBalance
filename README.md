# JNSQ_ShuttleBalance

面向 **KSP 1.12.5 + JNSQ (2.7×)** 航天飞机玩法的自用 ModuleManager 平衡与增强补丁集。

## 包含补丁
- **`ShuttleJNSQPatch.cfg`**：
  - 针对 JNSQ 2.7× 轨道 Δv 需求微调 `SSME`、`omsEngine`、`restock-srb-anvil-1`、`PC_5Seg_RSRM` 等发动机/固推性能。
  - 允许 SOCK `OV-100` 前/中/后机身表面贴附（`allowSrfAttach = 1`），方便挂载外储箱分离器。
- **`zz_ShuttleCustomEngines.cfg`**：
  - 克隆 `SSME_RS25_LH2`（基于原版 Vector 外形，适配液氢氧 LH2/O 与真实 RS-25D 参数）。
  - 克隆 `AJ10_190_Mono`（基于 `benjee10_AJ10_v2` 外形，使用单组元 `MonoPropellant` 的 OMS 引擎）。
- **`zz_OV100_Reviva_DE_MAS.cfg`**：
  - 为 `benjee10_shuttle_forwardFuselage`（OV-100 驾驶舱）添加 **Reviva** IVA 切换支持，默认使用 **`DE_MK3_Cockpit_Int_MAS`**（4 座 DE+MAS 现代玻璃座舱），支持在 VAB/SPH 或飞行中随时切换至 `OV-100 原版 (7座)` 或 `DE (RPM) 座舱`（4 座）。

## 依赖
- ModuleManager
- Shuttle Orbiter Construction Kit (`Benjee10_shuttleOrbiter`)
- （可选）Reviva、DE_IVAExtension、AvionicsSystems（用于 `zz_OV100_Reviva_DE_MAS.cfg`）
- （可选）Waterfall（复用 `SSME` 的 `engineID` 羽流效果）

## 安装
将 `GameData/JNSQ_ShuttleBalance` 复制到 KSP 安装目录的 `GameData/` 下即可。

## 许可证
[STARM Noncommercial License 1.0](LICENSE)。第三方 mod 资产及原始部件保留其原有许可证。
