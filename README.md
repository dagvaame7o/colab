# Google Colab-ийн үндэс

ESE Mongolia-ийн монгол хэлээр бэлтгэсэн Jupyter Book. Эхний бүлэгт notebook, runtime, санах ой болон хадгалалтыг хоёр нүдтэй жишээгээр тайлбарлана.

- [Номын эхний бүлэг](01-how-colab-works.md)
- [Colab дадлага](https://colab.research.google.com/github/dagvaame7o/colab/blob/main/notebooks/01-how-colab-works.ipynb)

## Хөрвүүлж үзэх

Node.js 22 орчинд:

```sh
BASE_URL=/colab npx --yes mystmd@1.15.0 build --html
mkdir -p _build/preview
ln -sfn ../html _build/preview/colab
python3 -m http.server 8000 --directory _build/preview
```

Браузераас `http://localhost:8000/colab/` хаягийг нээнэ.

## GitHub Pages

Репозиторын **Settings → Pages → Build and deployment → Source** хэсгээс **GitHub Actions** сонгоно. Дараа нь **Actions → Publish Jupyter Book → Run workflow** командыг ажиллуулна. Цаашид `main` салбар шинэчлэгдэх бүрд ном дахин хөрвүүлэгдэнэ. Вебийн суурь замыг GitHub Pages-ээс авч ашиглана.
