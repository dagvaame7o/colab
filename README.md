# Google Colab-ийн үндэс

ESE Mongolia-ийн монгол хэлээр бэлтгэсэн найман бүлэгтэй Jupyter Book. Colab дээр notebook үүсгэхээс эхлээд борлуулалтын өгөгдөл унших, цэвэрлэх, нэгтгэх, дүрслэх хүртэл суралцана. Төгсгөлийн бүлэг нь бие дааж гүйцэтгэх нэгдсэн дадлага.

- [Номыг GitHub Pages дээр унших](https://dagvaame7o.github.io/colab/)
- [Нэгдсэн дадлагын заавар](integrated-project.md)
- [Нэгдсэн дадлагыг Colab дээр нээх](https://colab.research.google.com/github/dagvaame7o/colab/blob/main/notebooks/08-integrated-project.ipynb)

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
