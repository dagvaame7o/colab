---
title: 3. CSV ба Excel өгөгдөл унших
description: Runtime-ийн түр хадгалалт, Google Drive, файлын замыг ялгаж, ижил өгөгдлийг хоёр форматаас pandas-аар уншина.
---

Өмнөх бүлгүүдэд кофены үнэ, борлуулсан аяганы тоог код дотроо бичсэн. Одоо борлуулалтын мэдээлэл бэлэн файлд байна гэж үзье. Python уг файлыг уншихын тулд **файл хаана байгаа**, **ямар замаар хандах**, **ямар функцээр унших** гэсэн гурван зүйлийг мэдэх хэрэгтэй.

Энэ бүлэгт компьютерээсээ CSV, Excel файлыг JupyterLite-д оруулж, `pandas`-аар уншина. Дараа нь Colab дээр Google Drive-аа холбоод Excel файлыг уншиж туршина.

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

| Байрлал | Файлд хэрхэн хандах вэ? | Дахин ашиглахдаа |
|---|---|---|
| **JupyterLite-ийн File Browser** | Файлаа notebook-той нэг хавтсанд оруулаад нэрээр нь уншина. Жишээ нь `cafe_sales.csv`. | Notebook нээгдсэн хавтас, файлын нэрийг **File Browser**-т шалгана. |
| **Тооцооллын орчны түр хадгалалт** | **Files** хэсгээс оруулна. Ердийн зам нь `/content/cafe_sales.csv`. | Өмнөх виртуал машинд оруулсан файлаа дахин байршуулна. |
| **Google Drive** | Drive-д файлаа хадгалаад Colab-д холбоно. Жишээ зам нь `/content/drive/MyDrive/ESE_Colab_04/cafe_sales.xlsx`. | Drive дахь эх файл үлдэнэ. Шинэ орчноос Drive-тай дахин холбогдож файлаа уншина. |

Notebook-ээ хүнд өгөхдөө өгөгдлийн файл хаана байгаа, код түүнд ямар замаар хандахыг хамт бичээрэй.

Энд **шинэ виртуал машин** гэдэг нь түр файл хадгалж байсан орчин солигдохыг хэлж байна. 2-р бүлэгт үзсэн **Restart session** нь Python-ийн санах ойг дахин эхлүүлэх үйлдэл. Файл байгаа эсэхийг **Files** хэсгээс эсвэл замыг нь шалгаж тогтооно.

## 3.3. JupyterLite-д файл оруулж, CSV унших

[**Дадлагын notebook-ийг JupyterLite дээр нээх**](https://dagvaame7o.github.io/colab/lite/lab/index.html?path=04-reading-files.ipynb)

1. 3.1 дэх холбоосуудаар `cafe_sales.csv`, `cafe_sales.xlsx` файлуудыг компьютертоо татна.
2. JupyterLite-ийн зүүн талын **File Browser** буюу хавтасны дүрсийг нээнэ. Хавтасны дээрх **Upload Files** товчоор файлуудаа notebook-той нэг хавтсанд оруулна.
3. Файлын урьдчилсан харагдац нээгдвэл `04-reading-files.ipynb` таб руу буцаж, эхний кодын нүдийг ажиллуулна. Хоёр файлын ард `True` гарвал CSV унших нүд рүү орно. `False` гарвал самбарт байгаа файл, хавтасны нэрийг кодтой тулгана.

```python
import pandas as pd

sales_csv = pd.read_csv("cafe_sales.csv", encoding="utf-8", parse_dates=["date"])
sales_csv.head(3)
```

`import pandas as pd` нь pandas санг **pd** гэсэн богино нэрээр ашиглах боломж олгоно. `read_csv()` файл дахь мөр, баганыг **DataFrame** буюу pandas-ийн хүснэгт болгон уншина. Жишээ файлын баганууд таслалаар тусгаарлагдсан бөгөөд кирилл бичвэрийг UTF-8 кодчиллоор хадгалсан. `head(3)` нь эхний гурван мөрийг харуулна.

## 3.4. JupyterLite-д Excel-ийн ажлын хуудас унших

Notebook-ийн `openpyxl` бэлтгэх нүдийг ажиллуулаад дуусахыг хүлээнэ. Дараа нь өөрийн оруулсан Excel файлын **Sales** хуудсыг уншина.

```python
sales_excel = pd.read_excel(
    "cafe_sales.xlsx", sheet_name="Sales", engine="openpyxl", parse_dates=["date"]
)
sales_excel.head(3)
```

Excel файл хэд хэдэн ажлын хуудастай байж болно. `sheet_name="Sales"` гэж өгснөөр **Sales** нэртэй хуудсыг сонгоно. Хуудасны нэрийг мэдэхгүй бол `pd.ExcelFile("cafe_sales.xlsx", engine="openpyxl").sheet_names` гэж ажиллуулаад жагсаалтыг харна.

## 3.5. Файл зөв уншигдсан эсэхийг шалгах

Файлаа зөв сонгосон эсэхийг хүснэгтийн хэмжээ, баганын нэрээр эхэлж шалгана. Энэ жишээнд CSV болон Excel хоёулаа **12 мөр, 7 багана** өгөх ёстой. Нэг хэвийн огноотой файлыг уншихдаа `parse_dates=["date"]` гэж зааж болно. Баганын төрөл, дутуу утга, давхардлыг [4-р бүлэгт](06-filter-sort-export.md) тэмдэглэж сурна.

```python
print(sales_csv.shape, sales_excel.shape)
print(sales_csv.columns.tolist())
print(sales_excel.columns.tolist())
pd.testing.assert_frame_equal(sales_csv, sales_excel, check_dtype=False)
```

| Илэрсэн асуудал | Эхлээд шалгах зүйл |
|---|---|
| `FileNotFoundError` | JupyterLite дээр файлын нэр, хавтсаа **File Browser**-т шалга. Файл харагдаж байвал Python орчин ачаалагдаж дууссаны дараа нүдээ дахин ажиллуул. Colab дээр **Copy path** ашигла. |
| CSV ганц багана болж уншигдсан | CSV файлыг текстээр нээгээд тусгаарлагчийг хар. Цэг таслалтай файл бол `read_csv(..., sep=";")` гэж заана. |
| Excel-ийн ажлын хуудас олдохгүй байна | `pd.ExcelFile(excel_path).sheet_names` ажиллуулаад нэрийг нь яг тааруул. |

Шаардлагатай бол `Path(excel_path).is_file()`-ээр тухайн замд файл байгаа эсэхийг шалгаж болно. Энэ үйлдэлд эхлээд `from pathlib import Path` гэж оруулна.

### GitHub дахь дадлагын файлыг шууд унших

Colab-д `read_csv()`-д компьютер эсвэл Drive дахь замын оронд CSV файлын шууд холбоос өгч болно. Дараагийн бүлгүүдийн бэлэн Colab notebook-ууд жишээ өгөгдлөө ингэж уншдаг. Файлыг өөрөө байршуулсан бол `source`-д **Copy path**-аар хуулсан замаа бичнэ.

```python
source = "https://raw.githubusercontent.com/dagvaame7o/colab/main/data/cafe_sales.csv"
sales = pd.read_csv(source, encoding="utf-8")
sales.head(3)
```

(id-3-6)=
## 3.6. Google Drive-аа Colab-д холбож, Excel унших

[Excel файлыг](https://dagvaame7o.github.io/colab/_public/data/cafe_sales.xlsx) Google Drive-ийн **My Drive** доторх **ESE_Colab_04** гэсэн хавтсанд оруулна. Дараа нь энэ нүдийг ажиллуулж Drive-тай холбогдох цонхны зөвшөөрлийг өөрийн Google бүртгэлээр баталгаажуулна. `drive.mount()` команд нь Drive дахь файл руу Colab-ийн кодоос хандах боломж олгоно.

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

CSV-д Excel шиг ажлын хуудас байдаггүй. Excel файл хэд хэдэн ажлын хуудастай байж болох тул `sheet_name="Sales"` гэж аль хуудсыг уншихыг заасан. Энэ `.xlsx` файлыг pandas `openpyxl` сангаар уншина. Хэрэв энэ санг суулгахыг хүссэн алдаа гарвал Colab-ийн тусдаа кодын нүдэнд `%pip install openpyxl` ажиллуулаад унших нүдээ давтана.

:::{note}
Энэ жишээнд зам, файлын формат хоёр тусдаа сонголт гэдгийг анзаараарай. Drive-д байгаа CSV-д `read_csv()` хэрэглэнэ. Түр хадгалалтад байршуулсан Excel-д `read_excel()` хэрэглэнэ.
:::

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
