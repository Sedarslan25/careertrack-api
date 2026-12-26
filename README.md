# CareerTrack API

**C# ve ASP.NET Core Minimal API ile iş başvurularını kaydeden, durumlarını güncelleyen ve filtreleyen REST servisi.**

Aynı anda birkaç şirkete başvurduğunuzda görüşmeye geçtiğiniz kayıtları ayrı görmek isteyebilirsiniz. CareerTrack bunu tek bir durum filtresiyle sağlar.

## Örnek kullanım

Bir kayıt oluşturup durumunu Applied değerinden Interview değerine değiştirin. Ardından `GET /api/applications?status=Interview` isteğiyle listeyi kontrol edin. Kayıtlar bellekte tutulduğu için sunucu yeniden başladığında değişiklikler kaybolur.

## Çalıştırma

.NET SDK ile proje klasöründe `dotnet run` çalıştırın. Terminalde yazan adresin sonuna `/api/applications` ekleyin.

<details>
<summary>Teknik ayrıntılar ve kurulum notları</summary>

## Features

- Create, list, retrieve, update status, and delete job applications
- Optional status filtering (`Saved`, `Applied`, `Interview`, `Offer`, `Rejected`)
- Request validation for company and role fields
- In-memory data store to keep setup friction low
- Clear endpoint examples in the README

## Run locally

```bash
dotnet run
```

Try it in another terminal:

```bash
curl http://localhost:5000/api/applications
```

Create an entry:

```bash
curl -X POST http://localhost:5000/api/applications -H "Content-Type: application/json" -d "{\"company\":\"Example Studio\",\"role\":\"Backend Intern\",\"status\":\"Applied\"}"
```

## Design note

The API deliberately uses in-memory data, so records reset when the process stops. A database, user authentication, and pagination would be sensible next production steps.

</details>
