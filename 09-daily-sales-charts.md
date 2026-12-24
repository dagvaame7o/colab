---
title: 9. Салбар, өдрийн борлуулалтыг графикаар харьцуулах
description: Өдөр, салбараар нэгтгэсэн борлуулалтыг Matplotlib-аар зэрэгцүүлсэн баганан болон шугаман графикаар харьцуулна.
---

Нэг өдөр аль салбар илүү борлуулалттай байсан бэ? Маргааш нь салбар тус бүрийн борлуулалт хэрхэн өөрчлөгдсөн бэ? [8-р бүлэгт](08-daily-sales-pivot.md) гаргасан өдөр, салбарын дөрвөн мөрөөр энэ хоёр асуултыг авч үзье.

[Өдөр, салбараар нэгтгэсэн CSV татах](/data/cafe_sales_daily.csv)

## 9.1. Графикт оруулах хүснэгтийг бэлтгэх

`daily` хүснэгтийн мөр бүр нэг өдөр, нэг салбарын нийлбэр. `pivot()` нь өдрийг мөрөөр, салбарыг баганаар байрлуулна. `total_sales_mnt` баганаас борлуулалтын дүнг авна. Өдрүүдийг эрэмбэлсний дараа `div(1000)`-аар графикийн нэгжийг мянган төгрөгт шилжүүлнэ. Жишээлбэл, хүснэгтийн **100 000 ₮** нь графикт **100** гэж харагдана. {cite:p}`pandas-reshape-table,pandas-read-csv`

```python
import pandas as pd

url = "https://raw.githubusercontent.com/dagvaame7o/colab/main/data/cafe_sales_daily.csv"
daily = pd.read_csv(url, encoding="utf-8", parse_dates=["date"])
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

## 9.2. Баганан графикаар нэг өдрийн салбаруудыг зэрэгцүүлэх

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

## 9.3. Шугаман графикаар салбар бүрийн өөрчлөлтийг харах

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

## 9.4. Номын хуудсан дээр турших

Notebook-ийг нээгээд кодын нүд бүрийг дээрээс доош **Shift + Enter** эсвэл **▶** товчоор ажиллуул. Хоёр салбарын багана, шугам гарсныг шалга. Дараа нь **2-р кодын нүдний** `view_branch`-ийг `"Хотхон"` болгоод тэр нүднээс эхлэн дахин ажиллуул. Хоёр графикт зөвхөн Хотхоны **65 000 ₮, 140 000 ₮** гэсэн хоёр дүн гарна. {cite:p}`jupyterlite-browser`

::::{dropdown} Python дадлагын notebook нээх
:::{iframe} /colab/lite/notebooks/index.html?path=09-daily-sales-charts.ipynb
:title: JupyterLite дээр борлуулалтын график байгуулах дадлага
:width: 100%
:::
::::

[Notebook-ийг тусдаа цонхоор нээх](https://dagvaame7o.github.io/colab/lite/notebooks/index.html?path=09-daily-sales-charts.ipynb)

## 9.5. Colab дээр өөрөө ажиллах

[**Colab дээр нээх**](https://colab.research.google.com/github/dagvaame7o/colab/blob/main/notebooks/09-daily-sales-charts.ipynb) · [Notebook файл татах](/notebooks/09-daily-sales-charts.ipynb)

1. Хоёр графикийг байгуул. Нэг өдрийн салбаруудын зөрүүг баганан графикаас унш.
2. `view_branch = "Төв"` гэж өөрчлөөд дараагийн нүдүүдийг ажиллуул. Өдрийн өөрчлөлт `−50 000 ₮` болохыг шалга.
3. `view_branch = "Бүгд"` болгож буцаагаад шугаман графикийн гарчгийг хоёр өдрийн ажиглалтыг илтгэхээр өөрчил.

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

## Эх сурвалж

```{bibliography}
```
