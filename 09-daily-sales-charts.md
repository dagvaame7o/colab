---
title: 7. График байгуулж, үр дүнг тайлбарлах
description: Өдөр, салбараар нэгтгэсэн борлуулалтыг Matplotlib-аар зэрэгцүүлсэн баганан болон шугаман графикаар харьцуулна.
---

Нэг өдөр аль салбар илүү борлуулалттай байсан бэ? Маргааш нь салбар тус бүрийн борлуулалт хэрхэн өөрчлөгдсөн бэ? [6-р бүлэгт](08-daily-sales-pivot.md) гаргасан өдөр, салбарын дөрвөн мөрөөр энэ хоёр асуултыг авч үзье.

[Өдөр, салбараар нэгтгэсэн CSV татах](https://dagvaame7o.github.io/colab/_public/data/cafe_sales_daily.csv)

## 7.1. Графикт оруулах хүснэгтийг бэлтгэх

[6-р бүлэгт](08-daily-sales-pivot.md) хадгалсан `cafe_sales_daily.csv`-г энэ notebook-д оруул. Уг файл байхгүй бол код номын бэлэн жишээг уншина. `daily` хүснэгтэд өдөр, салбарын хослол бүр нэг мөртэй тул `pivot()` тэр дүнг дахин нийлбэрлэхгүйгээр өдрөөр мөр, салбараар багана болгон байрлуулна. Өдрүүдийг эрэмбэлсний дараа `div(1000)`-аар графикийн нэгжийг мянган төгрөгт шилжүүлнэ. Жишээлбэл, хүснэгтийн **100 000 ₮** нь графикт **100** гэж харагдана. {cite:p}`pandas-reshape-table,pandas-read-csv`

```python
from pathlib import Path

import pandas as pd

local_file = Path("cafe_sales_daily.csv")
url = "https://raw.githubusercontent.com/dagvaame7o/colab/main/data/cafe_sales_daily.csv"
source = local_file if local_file.is_file() else url
daily = pd.read_csv(source, encoding="utf-8", parse_dates=["date"])
print(f"Уншсан өдөр-салбарын мөр: {len(daily)}")
```

```python
import matplotlib.pyplot as plt

view_branch = "Бүгд"

wide = daily.pivot(index="date", columns="branch", values="total_sales_mnt")
wide = wide.sort_index()
if view_branch != "Бүгд" and view_branch not in wide.columns:
    raise ValueError("Салбарыг Бүгд, Төв, Хотхон гэсэн утгаас сонгоно уу.")

selected = wide if view_branch == "Бүгд" else wide[[view_branch]]
scaled = selected.div(1000)
day_labels = wide.index.strftime("%Y-%m-%d")
y_max = wide.max().max() / 1000 * 1.24

styles = {
    "Төв": {"color": "#185A7A", "marker": "o", "linestyle": "-"},
    "Хотхон": {"color": "#A75C17", "marker": "s", "linestyle": "--"},
}
display(selected)
```

Энд салбарыг ганцаар нь сонгосон ч `y_max`-ийг бүх өгөгдлөөр тооцно. Ингэснээр хоёр график, сонголт бүрийг ижил босоо хэмжээсээр харьцуулж болно.

## 7.2. Баганан графикаар нэг өдрийн салбаруудыг зэрэгцүүлэх

Өдөр бүрд нэг байрлал өгч, салбарын багануудыг төвөөс нь бага зэрэг зөрүүлж зурна. `ax_bar.bar()`-ын хоёр дахь аргумент нь баганын өндрийг өгнө. `bar_label()`-аар дүнг баганын дээр тавина. Босоо тэнхлэгийг тэгээс эхлүүлэхэд баганын өндөр борлуулалтын хэмжээтэй шууд харьцуулагдана. {cite:p}`matplotlib-grouped-bars,matplotlib-bar-label,ons-chart-axes`

```python
fig_bar, ax_bar = plt.subplots(figsize=(7.4, 4.1))
positions = list(range(len(scaled)))
width = 0.34

for i, branch in enumerate(scaled.columns):
    offset = (i - (len(scaled.columns) - 1) / 2) * width
    branch_x = [position + offset for position in positions]
    bars = ax_bar.bar(
        branch_x, scaled[branch], width=width * 0.92,
        color=styles[branch]["color"], label=branch,
    )
    ax_bar.bar_label(bars, fmt="%g", padding=3)

ax_bar.set_xticks(positions, labels=day_labels)
ax_bar.set(
    title="Өдөр бүрийн борлуулалтыг салбараар харьцуулах",
    xlabel="Өдөр",
    ylabel="Борлуулалт (мянган төгрөг)",
    ylim=(0, y_max),
)
ax_bar.set_axisbelow(True)
ax_bar.grid(axis="y", color="#DFE8EF")
ax_bar.legend(loc="upper left", frameon=False, ncol=2)
fig_bar.tight_layout()
plt.show()
```

:::{figure} figures/cafe-daily-sales-bars.png
:alt: Арван хоёрдугаар сарын 1-нд Төв 100, Хотхон 65 мянган төгрөг. Арван хоёрдугаар сарын 2-нд Төв 50, Хотхон 140 мянган төгрөг.
:width: 92%

Өдөр бүрийн хоёр салбарын дүнг нэг сууриас зэрэгцүүлэв.
:::

12-р сарын 1-нд Төв салбар Хотхоноос **35 000 ₮-өөр** өндөр борлуулалттай. 12-р сарын 2-нд Хотхон салбар Төвөөс **90 000 ₮-өөр** өндөр борлуулалттай.

### Хугацааны нийт дүнг нэг баганаар харьцуулах

Дээрх график өдөр бүрийн зөрүүг харуулсан. **Хугацааны нийлбэрээр** салбаруудыг харьцуулахад салбар бүрд нэг багана байхад хангалттай. `wide` хүснэгтийн салбар бүрийн баганыг өдрөөр нийлбэрлээд мянган төгрөгт шилжүүлнэ. Энэ жишээнд өдөр, салбар бүрийн дүн бүрэн байгаа.

```python
period_totals = wide.sum().div(1000)
fig, ax = plt.subplots()
bars = ax.bar(period_totals.index, period_totals)
ax.bar_label(bars, fmt="%.0f", padding=3)
ax.set(title="Хоёр өдрийн нийт борлуулалт", xlabel="Салбар", ylabel="Мянган төгрөг")
ax.set_ylim(0, period_totals.max() * 1.15)
plt.show()
```

Энэ хоёр өдрийн нийлбэрээр Төв **150**, Хотхон **205 мянган төгрөгийн** борлуулалттай. Нэгдсэн дадлагад долоо хоногийн дүнг мөн энэ аргаар дүрсэлнэ.

## 7.3. Шугаман графикаар салбар бүрийн өөрчлөлтийг харах

`ax_line.plot()`-д хэвтээ тэнхлэгийн утгаар бодит огноонууд, босоо тэнхлэгт тухайн салбарын борлуулалтыг өгнө. Өгөгдсөн хоёр өдрийг маркераар тэмдэглэж, салбаруудыг өнгө, шугамын хэлбэрээр ялгав. `set_xticks()` нь ажигласан өдрүүдийн шошгыг харуулна. {cite:p}`matplotlib-axes-plot,matplotlib-set-xticks,ons-line-chart`

```python
fig_line, ax_line = plt.subplots(figsize=(7.4, 4.1))

for branch in scaled.columns:
    ax_line.plot(
        scaled.index, scaled[branch], label=branch,
        linewidth=2.5, markersize=7, **styles[branch],
    )

ax_line.set_xticks(scaled.index, labels=day_labels)
ax_line.set(
    title="Салбар бүрийн борлуулалтын өдрийн өөрчлөлт",
    xlabel="Өдөр",
    ylabel="Борлуулалт (мянган төгрөг)",
    ylim=(0, y_max),
)
ax_line.margins(x=0.13)
ax_line.set_axisbelow(True)
ax_line.grid(axis="y", color="#DFE8EF")
ax_line.legend(loc="upper left", frameon=False, ncol=2)
fig_line.tight_layout()
plt.show()
```

:::{figure} figures/cafe-daily-sales-lines.png
:alt: Төв салбарын борлуулалт 100-аас 50 мянган төгрөг болж буурч, Хотхон салбарынх 65-аас 140 мянган төгрөг болж өссөн шугаман график.
:width: 92%

Цэг бүр тухайн өдрийн борлуулалтын нийлбэрийг харуулна.
:::

Эхний болон сүүлийн өдрийн дүнг хасаж өөрчлөлтийг төгрөгөөр шалгая.

```python
change = selected.iloc[-1] - selected.iloc[0]
display(change.to_frame(name="Өөрчлөлт, ₮"))
```

Төв салбарын борлуулалт **50 000 ₮-өөр буурсан**. Хотхоных **75 000 ₮-өөр нэмэгдсэн**. Энэ дүгнэлт нь ажигласан хоёр өдрийн өөрчлөлтийг илэрхийлнэ.

## 7.4. Номын хуудсан дээр турших

Notebook-ийг нээгээд кодын нүд бүрийг дээрээс доош **Shift + Enter** эсвэл **▶** товчоор ажиллуул. Хоёр салбарын багана, шугам гарсныг шалга. Дараа нь **2-р кодын нүдний** `view_branch`-ийг `"Хотхон"` болгоод тэр нүднээс эхлэн дахин ажиллуул. Хоёр графикт зөвхөн Хотхоны **65 000 ₮, 140 000 ₮** гэсэн хоёр дүн гарна. {cite:p}`jupyterlite-browser`

::::{dropdown} Python дадлагын notebook нээх
:::{iframe} /colab/lite/notebooks/index.html?path=09-daily-sales-charts.ipynb
:title: JupyterLite дээр борлуулалтын график байгуулах дадлага
:width: 100%
:::
::::

[Notebook-ийг тусдаа цонхоор нээх](https://dagvaame7o.github.io/colab/lite/notebooks/index.html?path=09-daily-sales-charts.ipynb)

## 7.5. Colab дээр өөрөө ажиллах

[**Colab дээр нээх**](https://colab.research.google.com/github/dagvaame7o/colab/blob/main/notebooks/09-daily-sales-charts.ipynb) · [Notebook файл татах](https://dagvaame7o.github.io/colab/_public/notebooks/download.html?file=09-daily-sales-charts.ipynb)

1. 6-р бүлгээс хадгалсан файлаа оруулж, өдрийн хоёр графикийг байгуул. Нэг өдрийн салбаруудын зөрүүг баганан графикаас унш.
2. `view_branch = "Төв"` гэж өөрчлөөд дараагийн нүдүүдийг ажиллуул. Өдрийн өөрчлөлт `−50 000 ₮` болохыг шалга.
3. `view_branch = "Бүгд"` болгож буцаагаад шугаман графикийн гарчгийг хоёр өдрийн ажиглалтыг илтгэхээр өөрчил. 7.2-ын сүүлийн жишээгээр хоёр өдрийн нийт дүнгийн баганан графикийг нэмж гарга.

## 7.6. Нэмэлт жишээ. Дундаж ба медианыг зэрэгцүүлэх

[6-р бүлгийн салбарын хүснэгт](08-daily-sales-pivot.md#branch-summary-basics) буюу `summary`-г ашиглана. [Жишээ notebook-ийг Colab дээр нээгээд](https://colab.research.google.com/github/dagvaame7o/colab/blob/main/notebooks/05-branch-summary.ipynb) бүх нүдийг дарааллаар ажиллуул. Нэг салбарт зэрэгцсэн хоёр багана гаргаж, дундаж ба медианыг харьцуулна. Уншихад хялбар болгохын тулд графикт өгөгдлөө 1000-д хувааж, босоо тэнхлэгээ **мянган төгрөгөөр** тэмдэглэсэн. Баганыг тэгээс эхлүүлснээр өндөр нь дүнгийн хэмжээг зөв илэрхийлнэ. {cite:p}`pandas-plot-bar,matplotlib-bar-label`

```python
import matplotlib.pyplot as plt

plot_data = summary[["mean_mnt", "median_mnt"]].div(1000)
plot_data = plot_data.rename(
    columns={"mean_mnt": "Дундаж", "median_mnt": "Медиан"}
)

fig, ax = plt.subplots(figsize=(7.5, 4.4))
plot_data.plot.bar(ax=ax, rot=0, color=["#185A7A", "#A75C17"], width=0.65)

ax.set_xlabel("Салбар")
ax.set_ylabel("Гүйлгээний дүн (мянган төгрөг)")
ax.set_ylim(0, plot_data.max().max() * 1.2)
ax.grid(axis="y", color="#DFE8EF")
ax.set_axisbelow(True)
ax.legend(frameon=False)

for bars in ax.containers:
    ax.bar_label(bars, fmt="%.1f", padding=3)

fig.tight_layout()
plt.show()
```

:::{figure} figures/cafe-branch-summary.png
:alt: Төв салбарын дундаж, медиан 25 мянган төгрөг. Хотхон салбарын дундаж 34.2, медиан 20 мянган төгрөг.
:width: 92%

Зохиомол өгөгдлийн 12 гүйлгээгээр тооцсон салбар бүрийн дундаж ба медиан.
:::

Энэ графикийн багана бүр **нэг гүйлгээний** дундаж эсвэл медианыг илэрхийлнэ. Харин 7.2-ын нийт дүнгийн графикт нэг багана нь тухайн салбарын **бүх гүйлгээний нийлбэр** юм.

## Өөрийгөө шалгаарай

:::{admonition} Дасгал 1. Аль графикаас унших вэ?
12-р сарын 2-нд салбаруудын хооронд хэдэн төгрөгийн зөрүү байсан бэ? Ямар графикаас үүнийг уншихад хялбар вэ?
:::

:::{dropdown} Хариу ба тайлбар
Зэрэгцүүлсэн баганууд 140 ба 50 мянган төгрөгийг харуулна. Хотхон салбарын борлуулалт **90 000 ₮-өөр өндөр** байв.
:::

:::{admonition} Дасгал 2. Шугаман графикийг өгүүлбэрээр тайлбарлах
Хоёр салбарын борлуулалт хоёр өдрийн хооронд хэрхэн өөрчлөгдсөнийг нэг өгүүлбэрээр бич.
:::

:::{dropdown} Хариу ба тайлбар
12-р сарын 1-нээс 2-ны хооронд Төв салбарын борлуулалт **50 000 ₮-өөр буурч**, Хотхон салбарынх **75 000 ₮-өөр нэмэгдсэн**.
:::

[Нэгдсэн дадлагад](integrated-project.md) шинэ өгөгдөл уншиж, цэвэрлээд, ямар хүснэгт ба графикаар асуултад хариулахыг өөрөө шийднэ.

## Эх сурвалж

```{bibliography}
```
