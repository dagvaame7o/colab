---
title: 5. Өгөгдөл цэвэрлэж, үр дүнг шалгах
description: Алдаатай борлуулалтын CSV-г pandas-аар оношилж, давхардлыг ялган, дутуу утга болон баганын төрлийг засна.
---

Кофе шопын борлуулалтын тайлан гаргахын өмнө **нэг гүйлгээ нэг мөр болсон эсэх**, **огноо ба дүн зөв төрлөөр уншигдсан эсэх**, **ямар мэдээлэл дутуу байгааг** шалгая. Энд [3-р бүлгийн](04-reading-files.md) 12 гүйлгээнд зориуд алдаа оруулсан сургалтын CSV ашиглана.

[Алдаатай жишээ CSV татах](https://dagvaame7o.github.io/colab/_public/data/cafe_sales_dirty.csv)

## 5.1. Эхлээд оношлох

[4-р бүлгийн шалгалтаа](06-filter-sort-export.md) алдаатай файлд давтъя. Огнооны бичсэн хэлбэрийг эхээр нь харахын тулд CSV уншихдаа `parse_dates` ашиглахгүй. `2 аяга` шиг утга яагаад тоогоор уншигдахгүй байгааг баганын утгыг харж тогтооно. {cite:p}`pandas-read-csv,pandas-isna,pandas-missing-data`

```python
import pandas as pd

url = "https://raw.githubusercontent.com/dagvaame7o/colab/main/data/cafe_sales_dirty.csv"
raw = pd.read_csv(url, encoding="utf-8")
print(f"Эхний мөрийн тоо: {len(raw)}")
print(f"Эхний баганын тоо: {raw.shape[1]}")
print(raw.dtypes)
print(raw.isna().sum())
```

Эх файл **13 мөр, 7 баганатай**. `period` болон `sales_mnt` тус бүр нэг дутуу утгатай. `cups` ба `date` баганууд бичвэрээр уншигдана. Бичвэрийн төрлийн нэр pandas-ийн хувилбараас хамааран `object` эсвэл `str` гэж харагдаж болно.

## 5.2. Давхардсан дугаартай мөрүүдийг тулгах

Нэг гүйлгээг `receipt_id` дугаараар танина. `duplicated(..., keep=False)` нь ижил дугаартай **бүх** мөрийг буцаан шалгахад хэрэгтэй. Энд R007-ийн хоёр мөрийн бүх багана ижил байна. `drop_duplicates()`-ийг багана заалгүй ашиглахад бүх баганаараа ижил мөрүүдээс нэгийг үлдээнэ. {cite:p}`pandas-duplicated,pandas-drop-duplicates`

```python
same_id = raw.duplicated(subset="receipt_id", keep=False)
print(f"Ижил дугаартай мөр: {same_id.sum()}")
display(raw.loc[same_id])

unique = raw.drop_duplicates().copy()
conflicts = unique.duplicated(subset="receipt_id", keep=False)
print(f"Хуулбар хассаны дараах мөр: {len(unique)}")
print(f"Нягтлах дугаартай мөр: {conflicts.sum()}")
```

Хуулбарыг хасахад **12 мөр** үлдэж, давтан нягтлах дугаар байхгүй. Хэрэв ижил дугаартай мөрүүдийн дүн, огноо зэрэг нь зөрвөл эх баримтаар алиныг нь зөв болохыг тогтооно. R002, R004 хоёр 25 000 ₮-ийн ижил дүнтэй ч тус бүр өөр дугаартай учраас хоёуланг нь үлдээнэ.

## 5.3. Тоо ба огнооны төрлийг засах

R008-ийн аяганы тоо `2 аяга` гэж бичигдсэн. Танигдсан ` аяга` төгсгөлийг аваад `to_numeric()`-аар тоо болгоно. `errors="coerce"` нь хөрвөөгүй утгыг дутуу гэж тэмдэглэнэ. Хөрвүүлэлтийн өмнө утгатай байсан мөрийг тусад нь шалгаснаар **анхнаасаа дутуу** болон **хөрвүүлж чадаагүй** тохиолдлыг ялгана. Том `I` үсэгтэй `Int64` төрөл бүхэл тоо болон дутуу утгыг хамт хадгална. {cite:p}`pandas-to-numeric,pandas-nullable-integer`

```python
clean = unique.copy()
cups_text = clean["cups"].astype("string").str.strip().str.removesuffix(" аяга")
cups_number = pd.to_numeric(cups_text, errors="coerce")
bad_cups = clean["cups"].notna() & cups_number.isna()
print(f"Тоо болж хөрвөөгүй мөр: {bad_cups.sum()}")
display(clean.loc[bad_cups, ["receipt_id", "cups"]])

clean["cups"] = cups_number.astype("Int64")
clean["sales_mnt"] = clean["sales_mnt"].astype("Int64")
```

Огнооны үндсэн хэлбэр нь `жил-сар-өдөр`. Энэ сургалтын файлд ташуу зураастай R010-ийн огноог `өдөр/сар/жил` хэлбэрээр оруулсан. Тиймээс `02/12/2026`-г **2026 оны 12-р сарын 2** гэж уншина. Хоёр хэлбэрийг `format`-аар тодорхой заана. Аль ч хэлбэрт таараагүй утга `NaT` болж, шалгах мөрөнд гарна. {cite:p}`pandas-to-datetime`

```python
dates = clean["date"]
iso_dates = pd.to_datetime(dates, format="%Y-%m-%d", errors="coerce")
slash_dates = pd.to_datetime(dates, format="%d/%m/%Y", errors="coerce")
parsed_dates = iso_dates.fillna(slash_dates)
bad_dates = dates.notna() & parsed_dates.isna()
print(f"Огноо болж хөрвөөгүй мөр: {bad_dates.sum()}")
display(clean.loc[bad_dates, ["receipt_id", "date"]])
clean["date"] = parsed_dates
```

## 5.4. Дутуу утгыг нөхөх үндэслэлийг шалгах

Энэ жишээ өгөгдөлд борлуулалтын дүн нь **аяганы тоо × нэгж үнэ**. R004-ийн хоёр орц мэдэгдэж байгаа тул дутуу дүнг `5 × 5 000 = 25 000 ₮` гэж нөхнө. Хөнгөлөлт, татвар тусдаа тооцогддог өгөгдөлд эхлээд дүнгийн тодорхойлолтыг шалгана. R006-ийн гүйлгээний үе (`period`) тодорхойгүй тул дутуу хэвээр үлдээнэ. Энэ мөрийн өдөр, салбар, дүн мэдэгдэж байгаа учраас өдөр, салбарын нийлбэрт оруулж болно. {cite:p}`pandas-missing-data,pandas-boolean-indexing`

```python
calculated = clean["cups"] * clean["unit_price_mnt"]
can_fill = clean["sales_mnt"].isna() & calculated.notna()
clean.loc[can_fill, "sales_mnt"] = calculated.loc[can_fill]
print(f"Нөхсөн борлуулалтын дүн: {can_fill.sum()}")

remaining = clean.isna().any(axis=1)
display(clean.loc[remaining])
```

## 5.5. Засварын үр дүнг шалгах

Мөрийн тоо, давхардсан дугаар, баганын төрөл, үлдсэн дутуу утгаа дахин шалга. Борлуулалтын дүн ба тооцсон дүн хоёулаа байгаа мөрүүдэд зөрүү байгаа эсэхийг мөн харна.

```python
comparable = clean["sales_mnt"].notna() & calculated.notna()
mismatch = comparable & clean["sales_mnt"].ne(calculated)
print(f"Эцсийн мөрийн тоо: {len(clean)}")
print(f"Давхардсан дугаартай мөр: {clean['receipt_id'].duplicated(keep=False).sum()}")
print(f"Тооцоотой зөрсөн борлуулалтын дүн: {mismatch.sum()}")
print(f"Үлдсэн дутуу утга: {clean.isna().sum().sum()}")
display(pd.DataFrame({"Төрөл": clean.dtypes.astype(str), "Дутуу": clean.isna().sum()}))
```

| Шалгалт | Эх өгөгдөл | Засварын дараа |
|---|---|---|
| Мөрийн тоо | 13 | 12 |
| R007 | Бүх баганаараа ижил хоёр мөр | Нэг мөр |
| R008-ийн `cups` | `2 аяга` гэсэн бичвэр | `2` гэсэн бүхэл тоо |
| R010-ийн `date` | `02/12/2026` гэсэн бичвэр | 2026-12-02 гэсэн огноо |
| R004-ийн `sales_mnt` | Дутуу | 25 000 ₮ |
| R006-ийн `period` | Дутуу | Нягтлах нэг утга |

4-р бүлгийн адил хүснэгтээ шинэ CSV файлд бичээд буцааж уншина. Гүйлгээний тоо ба дүнгийн нийлбэр хадгалах явцад өөрчлөгдөөгүйг `assert`-аар тулгана. Нөхцөл биелээгүй бол энэ нүд алдаа өгч, цааш үргэлжлүүлэхээс өмнө шалтгааныг шалгана. {cite:p}`pandas-to-csv,pandas-read-csv`

```python
output_file = "cafe_sales_clean.csv"
clean.to_csv(output_file, index=False, encoding="utf-8", date_format="%Y-%m-%d")
saved = pd.read_csv(output_file, encoding="utf-8")
assert len(saved) == len(clean)
assert saved["sales_mnt"].sum() == clean["sales_mnt"].sum()
```

## 5.6. Номын хуудсан дээр турших

Notebook-ийг нээгээд кодын нүд бүрийг дээрээс доош **Shift + Enter** эсвэл **▶** товчоор ажиллуул. Эхний хувилбарт 12 мөр, 1 дутуу утга үлдэхийг шалга. Дараа нь **3-р кодын нүдний** `alternate_cups` утгыг `None`-оос `"хоёр"` болгож өөрчил. Тэр нүднээс эхлэн дахин ажиллуулахад R008 тоонд хөрвөхгүй, эцэст нь хоёр дутуу утга үлдэнэ. Python браузер дотор ажиллана. {cite:p}`jupyterlite-browser,jupyterlite-python-files`

::::{dropdown} Python дадлагын notebook нээх
:::{iframe} /colab/lite/notebooks/index.html?path=07-clean-sales-data.ipynb
:title: JupyterLite дээр өгөгдөл цэвэрлэх дадлага
:width: 100%
:::
::::

[Notebook-ийг тусдаа цонхоор нээх](https://dagvaame7o.github.io/colab/lite/notebooks/index.html?path=07-clean-sales-data.ipynb)

## 5.7. Colab дээр өөрөө ажиллах

[**Colab дээр нээх**](https://colab.research.google.com/github/dagvaame7o/colab/blob/main/notebooks/07-clean-sales-data.ipynb) · [Notebook файл татах](https://dagvaame7o.github.io/colab/_public/notebooks/download.html?file=07-clean-sales-data.ipynb)

1. Эх CSV-д хэдэн мөр, дутуу утга байгааг тэмдэглэ. R007-ийн хоёр мөрийг тулга.
2. Бүрэн ижил хуулбарыг хасаж, `cups` болон `date`-ийн төрлийг зас.
3. R004-ийн дүнг нөхөөд R006-ийн `period`-ийг ямар мэдээллээр нягтлах хэрэгтэйг тайлбарла.
4. **3-р кодын нүдэнд** R008-ийн аяганы тоог `"хоёр"` гэж туршаад хөрвүүлж чадаагүй мөрийг шалга.
5. `alternate_cups = None` болгож буцаагаад бүх нүдийг дээрээс доош ажиллуул. **Files** хэсгээс `cafe_sales_clean.csv` файлаа тат. Дараагийн бүлгийн notebook-д энэ файлыг оруулж ашиглана.

## Өөрийгөө шалгаарай

:::{admonition} Дасгал 1. Ижил дугаар, өөр дүн
Хэрэв R007-ийн хоёр мөр 30 000 ₮ ба 35 000 ₮ гэсэн ялгаатай дүнтэй байвал бүх баганаар `drop_duplicates()` хийхэд хэдэн мөр нь үлдэх вэ? Дараа нь юу шалгах вэ?
:::

:::{dropdown} Хариу ба тайлбар
Хоёр мөр хоёулаа үлдэнэ. Гүйлгээний дугаараар давхардлыг дахин шалгахад R007-ийн хоёр мөр гарна. Дүнг төлбөрийн баримтаар тулгаад аль бичлэгийг ашиглахаа шийднэ.
:::

:::{admonition} Дасгал 2. Нөхөх үндэслэл хүрэлцэх үү?
Хэрэв R004-ийн аяганы тоо мөн дутуу байсан бол энэ бүлгийн код борлуулалтын дүнг тооцох уу? Яагаад?
:::

:::{dropdown} Хариу ба тайлбар
Борлуулалтын дүн дутуу хэвээр үлдэнэ. Үржвэрийн нэг орц мэдэгдэхгүй тул `calculated.notna()` тухайн мөрд худал утгатай байна.
:::

Цэвэрлэсэн CSV файлыг [дараагийн бүлэгт](08-daily-sales-pivot.md) ашиглаж, гүйлгээний түвшний мөрүүдийг өдөр ба салбарын түвшинд нэгтгэнэ.

## Эх сурвалж

```{bibliography}
```
