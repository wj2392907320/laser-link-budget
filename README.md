[README.md](https://github.com/user-attachments/files/36086723/README.md)
# 激光链路裕度计算 / Laser Link Budget Calculator

一个单文件、离线可用的自由空间光通信链路损耗与功率裕度计算器。无需安装、无后端、无外部依赖，双击 HTML 即可使用。

A single-file, offline link-budget calculator for free-space optical (laser) communication. No install, no backend, no external dependencies — just open the HTML file.

**在线演示 / Live demo:** https://YOUR-USERNAME.github.io/laser-link-budget/

> 把 `YOUR-USERNAME` 换成你的 GitHub 用户名 / replace `YOUR-USERNAME` with your GitHub username.

---

## 中文

### 这是什么

给定发射口径、发散角、接收口径、距离和大气衰减，快速估算接收端的链路损耗与功率裕度，并用曲线对比不同方案的可用距离。适合卫星激光通信、星地/星间链路、地面自由空间光通信的方案筛选与量级估算。

### 功能

- 参数改动即时重算，曲线与表格同步刷新
- 多条链路曲线同图对比（线宽一致，末端直接标注名称）
- 可调告警阈值，低于阈值区域高亮，自动给出可用距离
- 距离点表支持添加任意距离（0.01–1000 km），可随时移除
- 导出所选曲线的 CSV（1–100 km 逐公里），带 BOM，Excel 双击不乱码，也可直接拖进 Origin
- 所有数据保存在浏览器本地，不上传、不联网

### 计算公式

```text
光斑半径    r(d)     = d·θ + D1/2        (d: km, θ: μrad → r: mm)
衍射损耗    L_diff   = 20·log10( r / (D2/2) )
链路损耗    L_total  = L_diff + α·d
功率裕度    Margin   = P_tx − L_total − S
```

- `λ` 仅作记录，不参与计算（该简化模型不含波长相关的衍射与探测器响应）
- `S` 为探测灵敏度，单位 dBm，取负值
- 公式未做口径裁剪：`r < D2/2` 时 `L_diff` 为负；需要物理截止时勾选「口径裁剪」截到 0 dB

### 参数说明

| 符号 | 含义 | 单位 | 备注 |
| --- | --- | --- | --- |
| `λ` | 波长 | nm | 仅记录 |
| `D1` | 发射口径 | mm | |
| `θ` | 半发散角 | μrad | 若用全角，请先除以 2 |
| `D2` | 接收口径 | mm | |
| `α` | 大气损耗系数 | dB/km | 晴朗约 0.1，薄雾约 3 |
| `P_tx` | 发射功率 | dBm | |
| `S` | 探测灵敏度 | dBm | 负值 |
| `d` | 距离 | km | 1–100 km 绘图 |

### 使用方法

1. 浏览器打开 `index.html`，或访问上面的在线演示
2. 在顶部下拉框选择链路，下面的参数区可直接修改 `D1 / θ / D2 / α / P_tx / S`
3. 点「显示」勾选要一起对比的曲线；「仅当前」回到单条
4. 在距离点表输入任意距离，按回车或点「添加距离」
5. 点「导出所选曲线 CSV」导出当前勾选的曲线

### CSV 列

`链路名称, 波长_nm, 发射口径D1_mm, 半发散角_theta_urad, 接收口径D2_mm, 大气损耗_dB_per_km, 发射功率_dBm, 探测灵敏度_dBm, 距离_km, 光斑半径_mm, 衍射损耗_dB, 链路损耗_dB, 功率裕度_dB`

### 假设与限制

- 只考虑几何扩束与大气吸收的线性近似，未包含大气湍流、指向/跟踪误差、背景光、探测器噪声与饱和
- 结果为量级估算，用于方案比较；精确预算需结合具体链路模型
- 阈值默认 6 dB，是通用的可调告警线，并非某个标准的规定值

### 部署到 GitHub Pages

仓库 **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)`**，保存后一两分钟即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。

### 许可证

MIT，见 [LICENSE](LICENSE)。

---

## English

### What it is

A quick estimator for free-space optical link loss and power margin: given transmit aperture, divergence, receive aperture, distance and atmospheric attenuation, it plots margin versus distance and compares several designs side by side. Useful for satellite laser links, inter-satellite and ground-to-space scenarios, and early design trades.

### Features

- Live recalculation as you edit parameters
- Multiple curves on one plot, equal line weight, labelled at the end
- Adjustable warning threshold with a shaded sub-threshold band and an automatically computed maximum usable distance
- Add or remove arbitrary distances (0.01–1000 km) in the results table
- Export the selected curves to CSV (1–100 km, 1 km step) with a BOM so Excel and Origin open it cleanly
- Everything runs locally in the browser — no upload, no network

### Formulas

```text
spot radius     r(d)    = d·θ + D1/2      (d in km, θ in μrad → r in mm)
diffraction     L_diff  = 20·log10( r / (D2/2) )
total loss      L_total = L_diff + α·d
margin          Margin  = P_tx − L_total − S
```

`λ` is recorded only and does not enter the calculation. `S` is receiver sensitivity in dBm (negative). When `r < D2/2` the formula returns a negative diffraction loss; enable “aperture clipping” to floor it at 0 dB.

### Usage

1. Open `index.html`, or use the live demo above
2. Pick a link from the dropdown and edit `D1 / θ / D2 / α / P_tx / S`
3. Use “显示” to choose which curves are plotted, “仅当前” to go back to one
4. Add any distance in the table below the plot
5. Export the selected curves as CSV

### Limitations

The model covers geometric beam spreading and a linear atmospheric absorption term only. It does not include turbulence, pointing error, background light, detector noise or saturation, so treat the output as a design-trade estimate rather than a full link budget. The 6 dB threshold is a configurable warning line, not a standard.

### License

MIT — see [LICENSE](LICENSE).
