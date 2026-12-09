# Nanjing historical weather · 南京历史气象

南京城区附近，2008-01-01 至 2026-12-08，北京时间。

- [逐日气温](data/daily-temperature.csv)：6,917 天，NOAA 南京站实测、ERA5 与近期 IFS 分列。
- [逐小时气温和降水](data/hourly-weather.csv)：166,008 小时。包含 ERA5 与独立的近期 IFS 列。
- [站点质量标志](data/station-quality-flags.csv) 和 [按年覆盖统计](data/annual-coverage.csv)。
- [数据来源、字段和缺测说明](DATA.md)。

下载仓库到本地，用浏览器打开 `njhw.html`，无需联网。月图有温度 K 线和向下伸的逐日降水蓝柱；年图包含日最高／日最低及 31 天局部拟合。

空白不等于 0。逐小时降水是格点估计，而非雨量计实测；近期 IFS 不用于 ERA5 年度拟合。详细口径及来源以 DATA.md 为准。

Online version: [Nanjing Historical Weather](https://jtsjy.github.io/njhw/). The website and chart assets are in `site/`.
