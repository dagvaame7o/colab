---
title: 3. CSV ба Excel өгөгдөл унших
description: Runtime-ийн түр хадгалалт, Google Drive, файлын замыг ялгаж, ижил өгөгдлийг хоёр форматаас pandas-аар уншина.
---

Өмнөх бүлгүүдэд кофены үнэ, борлуулсан аяганы тоог код дотроо бичсэн. Одоо борлуулалтын мэдээлэл бэлэн файлд байна гэж үзье. Python уг файлыг уншихын тулд **файл хаана байгаа**, **ямар замаар хандах**, **ямар функцээр унших** гэсэн гурван зүйлийг мэдэх хэрэгтэй.

Энэ бүлгийг үзсэний дараа та файлыг компьютерээс Colab-д оруулах, Drive-аа холбож хадгалсан файлаас унших, CSV болон Excel-ийг `pandas`-ийн хүснэгт болгох чадвартай болно.

## 3.1. Дадлагын өгөгдөл

Доорх хоёр файлд **кофе шопын хоёр салбарын 12 зохиомол гүйлгээ** бий. Нэг мөр нь нэг гүйлгээ. Excel хувилбарын ажлын хуудасны нэр **Sales**.

[CSV файл татах](https://dagvaame7o.github.io/colab/_public/data/cafe_sales.csv) · [Excel файл татах](https://dagvaame7o.github.io/colab/_public/data/cafe_sales.xlsx)

| Багана | Утга |
|---|---|
| `receipt_id` | Гүйлгээний дугаар |
| `date` | Борлуулалтын огноо |
| `branch` | Салбарын нэр |
| `period` | Өглөө эсвэл үдээс хойш |
| `cups` | Зарсан аяганы тоо |
| `unit_price_mnt` | Нэг аяганы үнэ, төгрөгөөр |
| `sales_mnt` | Тухайн гүйлгээний борлуулалтын дүн, төгрөгөөр |

## 3.2. Файлаа хаана байрлуулах вэ?

| Байрлал | Colab-аас хэрхэн хандах вэ? | Шинэ виртуал машин авахад |
|---|---|---|
| **Тооцооллын орчны түр хадгалалт** | **Files** хэсгээс оруулна. Ердийн зам нь `/content/cafe_sales.csv`. | Өмнөх виртуал машинд оруулсан файлаа дахин байршуулна. |
| **Google Drive** | Drive-д файлаа хадгалаад Colab-д холбоно. Жишээ зам нь `/content/drive/MyDrive/ESE_Colab_04/cafe_sales.xlsx`. | Drive дахь эх файл үлдэнэ. Шинэ орчноос Drive-тай дахин холбогдож файлаа уншина. |

Notebook-ээ хүнд өгөхдөө өгөгдлийн файл хаана байгаа, код түүнд ямар замаар хандахыг хамт бичээрэй. {cite:p}`google-colab-faq,google-colab-external-data`

Энд **шинэ виртуал машин** гэдэг нь түр файл хадгалж байсан орчин солигдохыг хэлж байна. 2-р бүлэгт үзсэн **Restart session** нь Python-ийн санах ойг дахин эхлүүлэх үйлдэл. Файл байгаа эсэхийг **Files** хэсгээс эсвэл замыг нь шалгаж тогтооно. {cite:p}`google-colab-faq,jupyter-notebook,python-pathlib`

## 3.3. Компьютерээс CSV оруулж унших

1. `cafe_sales.csv` файлыг компьютертоо татна.
2. Colab-ийн зүүн талын **Files** буюу хавтасны дүрсийг нээнэ. **Upload** товчоор татсан файлаа сонгоно.
3. Файл жагсаалтад харагдмагц файлын цэснээс **Copy path** сонгож замыг хуулна. Файлын нэр таны татсан хувилбарт `cafe_sales (1).csv` болж өөрчлөгдсөн бол дэлгэцэд харагдсан замыг хэрэглэнэ. {cite:p}`google-colab-external-data`

```python
import pandas as pd

csv_path = "/content/cafe_sales.csv"
sales_csv = pd.read_csv(csv_path, encoding="utf-8")

sales_csv.head(3)
```

`import pandas as pd` нь pandas санг **pd** гэсэн богино нэрээр ашиглах боломж олгоно. `read_csv()` файл дахь мөр, баганыг **DataFrame** буюу pandas-ийн хүснэгт болгон уншина. Энэ жишээний файлын баганууд таслалаар тусгаарлагдсан бөгөөд кирилл бичвэрийг UTF-8 кодчиллоор хадгалсан. `head(3)` нь эхний гурван мөрийг харуулна. {cite:p}`pandas-tabular,pandas-read-csv`

## 3.4. Drive-д байгаа Excel файлыг унших

[Excel файлыг](https://dagvaame7o.github.io/colab/_public/data/cafe_sales.xlsx) Google Drive-ийн **My Drive** доторх **ESE_Colab_04** гэсэн хавтсанд оруулна. Дараа нь энэ нүдийг ажиллуулж Drive-тай холбогдох цонхны зөвшөөрлийг өөрийн Google бүртгэлээр баталгаажуулна. `drive.mount()` команд нь Drive дахь файл руу Colab-ийн кодоос хандах боломж олгоно. {cite:p}`google-colab-external-data,google-colab-faq`

```python
from google.colab import drive

drive.mount("/content/drive")
```

Colab-ийн **Files → drive → MyDrive → ESE_Colab_04** хэсэгт файл харагдана. Файлын нэр дээрх **Copy path** сонголтоор замаа дахин нягтлаад, Excel-ийн **Sales** ажлын хуудсыг уншина.

```python
import pandas as pd

excel_path = "/content/drive/MyDrive/ESE_Colab_04/cafe_sales.xlsx"
sales_excel = pd.read_excel(excel_path, sheet_name="Sales", engine="openpyxl")

sales_excel.head(3)
```

CSV-д Excel шиг ажлын хуудас байдаггүй. Excel файл хэд хэдэн ажлын хуудастай байж болох тул `sheet_name="Sales"` гэж аль хуудсыг уншихыг заасан. Энэ `.xlsx` файлыг pandas `openpyxl` сангаар уншина. Хэрэв энэ санг суулгахыг хүссэн алдаа гарвал Colab-ийн тусдаа кодын нүдэнд `%pip install openpyxl` ажиллуулаад унших нүдээ давтана. {cite:p}`pandas-tabular,pandas-read-excel`

:::{note}
Энэ жишээнд зам, файлын формат хоёр тусдаа сонголт гэдгийг анзаараарай. Drive-д байгаа CSV-д `read_csv()` хэрэглэнэ. Түр хадгалалтад байршуулсан Excel-д `read_excel()` хэрэглэнэ.
:::

## 3.5. Файл зөв уншигдсан эсэхийг шалгах

Файлаа зөв сонгосон эсэхийг хүснэгтийн хэмжээ, баганын нэрээр эхэлж шалгана. Энэ жишээнд CSV болон Excel хоёулаа **12 мөр, 7 багана** өгөх ёстой. Нэг хэвийн огноотой файлыг уншихдаа `parse_dates=["date"]` гэж зааж болно. Баганын төрөл, дутуу утга, давхардлыг [4-р бүлэгт](06-filter-sort-export.md) тэмдэглэж сурна. {cite:p}`pandas-tabular,pandas-read-csv,pandas-read-excel`

```python
print(sales_csv.shape, sales_excel.shape)
print(sales_csv.columns.tolist())
print(sales_excel.columns.tolist())
```

| Илэрсэн асуудал | Эхлээд шалгах зүйл |
|---|---|
| `FileNotFoundError` | Files хэсгээс файлаа олж **Copy path** ашигла. Drive дахь файл бол Drive холбогдсон эсэхийг шалга. |
| CSV ганц багана болж уншигдсан | CSV файлыг текстээр нээгээд тусгаарлагчийг хар. Цэг таслалтай файл бол `read_csv(..., sep=";")` гэж заана. |
| Excel-ийн ажлын хуудас олдохгүй байна | `pd.ExcelFile(excel_path).sheet_names` ажиллуулаад нэрийг нь яг тааруул. |

Шаардлагатай бол `Path(excel_path).is_file()`-ээр тухайн замд файл байгаа эсэхийг шалгаж болно. Энэ үйлдэлд эхлээд `from pathlib import Path` гэж оруулна. {cite:p}`python-pathlib,pandas-read-csv,pandas-read-excel`

### GitHub дахь дадлагын файлыг шууд унших

`read_csv()`-д компьютер эсвэл Drive дахь замын оронд CSV файлын шууд холбоос өгч болно. Дараагийн бүлгүүдийн бэлэн notebook-ууд жишээ өгөгдлөө ингэж уншдаг. Файлыг өөрөө байршуулсан бол `source`-д **Copy path**-аар хуулсан замаа бичнэ. {cite:p}`pandas-read-csv,google-colab-external-data`

```python
source = "https://raw.githubusercontent.com/dagvaame7o/colab/main/data/cafe_sales.csv"
sales = pd.read_csv(source, encoding="utf-8")
sales.head(3)
```

## 3.6. Веб дээр хадгалалтын ялгааг турших

Эхлээд CSV-г түр хадгалалтад оруулж уншаарай. Дараа нь Excel-ийг Drive-д байршуулж, Drive-тай холбоод унш. **Шинэ виртуал машин** товч дарсны дараа хоёр файлыг дахин уншихад юу өөрчлөгдсөнийг ажигла. Жишээ нь хадгалалт, холболт, унших функцийг загварчилсан симуляц юм.

:::{iframe} /colab/_public/interactive/file-storage.html
:title: Колабын түр файл ба Google Drive-ийн интерактив дасгал
:width: 100%
:::

[Дасгалыг тусдаа цонхоор нээх](https://dagvaame7o.github.io/colab/_public/interactive/file-storage.html)

## 3.7. Colab дээр өөрөө ажиллах

[**Colab дээр нээх**](https://colab.research.google.com/github/dagvaame7o/colab/blob/main/notebooks/04-reading-files.ipynb) · [Notebook файл татах](https://dagvaame7o.github.io/colab/_public/notebooks/download.html?file=04-reading-files.ipynb)

1. Notebook-оо Drive-д хуулбарлаад эхний нүднүүдийг ажиллуул. Энэ хэсэг номын репозитороос жишээ файлуудыг түр хадгалалтад татаж, хоёр хүснэгтийг харьцуулна.
2. CSV-г энэ бүлгийн холбоосоор компьютертоо татаад, Colab-ийн **Files → Upload**-аар өөрөө оруул. Хуулсан замаар `read_csv()` ажиллуул.
3. Excel файлаа Drive-д оруулаад, Drive-тай холбогдсоны дараа **Sales** ажлын хуудсыг `read_excel()`-ээр унш.
4. Хоёр хүснэгт хэдэн мөр, хэдэн баганатайг бич. Notebook-оо хаана хадгалсан, өгөгдлийн файл бүр хаана байгааг тусад нь тэмдэглэ.

## Өөрийгөө шалгаарай

:::{admonition} Дасгал 1. Файл яагаад олдохгүй байна вэ?
Notebook-оо Drive-д хадгалж, CSV файлаа Colab-ийн **Files** хэсгээр байршуулжээ. Маргааш шинэ runtime-д `/content/cafe_sales.csv` замыг уншихад файл олдсонгүй. Энэ CSV-г дахин ашиглах хоёр арга нэрлэ.
:::

:::{dropdown} Хариу ба тайлбар
CSV файлыг компьютерээс шинэ Colab орчинд дахин байршуулж болно. Мөн эх файлаа Drive-д хадгалаад, Drive-аа холбосны дараа Drive дахь замаар уншиж болно. Notebook хадгалагдсан нь түр хадгалалт дахь өгөгдөл Drive руу хуулсныг илэрхийлэхгүй.
:::

:::{admonition} Дасгал 2. Зам ба унших функц
CSV файлыг Drive-д хадгалсан, Excel файлыг түр хадгалалтад оруулсан гэж үзье. Аль файлыг ямар функцээр унших вэ? Excel-ийн ажлын хуудасны нэрийг хаана заах вэ?
:::

:::{dropdown} Хариу ба тайлбар
Drive дахь CSV-ийн замыг `pd.read_csv()`-д өгнө. Түр хадгалалт дахь Excel-ийн замыг `pd.read_excel()`-д өгч, `sheet_name="Sales"` гэж ажлын хуудсаа заана. Файлын формат нь функцээ, хадгалсан газар нь замаа сонгоход хамаарна.
:::

Дараагийн бүлэгт [уншсан хүснэгтийн бүтэц болон утгуудыг шалгаж](06-filter-sort-export.md), тодорхой нөхцөл хангасан гүйлгээг сонгоно.

## Эх сурвалж

```{bibliography}
```
