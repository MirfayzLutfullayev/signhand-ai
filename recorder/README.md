# SignHand — ma'lumot yozish yo'riqnomasi

Salom! Bu dastur o'zbek imo-ishora tilini o'rganadigan sun'iy intellekt uchun
namuna yig'adi. Sizning yozganlaringiz modelni o'qitish uchun ishlatiladi.

Rahmat — bu ish loyihaning eng muhim qismi. Ma'lumotsiz model o'rganmaydi.

---

## 1. Ishga tushirish

1. `signhand-recorder.html` faylini **Google Chrome** da ochin
   (faylni ikki marta bosish yetadi, yoki o'ng tugma → "Open with" → Chrome).
2. Chrome kameraga ruxsat so'raydi — **Allow** bosin.
3. Birinchi ochilishda 10-40 sekund kutiladi: ikkita model yuklanadi
   (qo'l ~8 MB, yuz ~3 MB).
   **Internet kerak** — faqat birinchi yuklanishda.

Hech narsa o'rnatish kerak emas. Hech narsa internetga **yuborilmaydi** —
hammasi sizning kompyuteringizda qoladi.

> Agar kamera ishlamasa: Chrome ishlatayotganingizni tekshirin (Edge yoki
> Firefox emas). Kamera boshqa dasturda ochiq bo'lsa, uni yopin.

---

## 2. Ismingizni yozing

Birinchi maydonga ismingiz yoki taxallusingizni yozing — masalan `aziz`.

**Bu juda muhim.** Modelni bir odamda o'qitib, boshqasida sinab ko'rish kerak.
Shunda u "harfni" o'rgangani yoki "bitta odamning qo'lini" o'rgangani ma'lum
bo'ladi. Ism bo'lmasa, aniqlik raqami yolg'on bo'ladi.

Bir necha kishi yozsa — har kim **o'z ismini** yozsin.

---

## 3. Qanday yozish

Belgini tanlang (harf, raqam yoki so'z), keyin **Yozish** tugmasini bosin.

Uch bosqich bo'ladi, ekranda yozib turadi:

| Bosqich | Rangi | Nima qilasiz |
|---|---|---|
| **Qo'lni shaklga keltiring** | sariq | qo'lni ko'tarib imo shakliga keltirasiz |
| **USHLAB TURING** | yashil | imoni bajarasiz — **asosiy qism** |
| **Qo'lni tushiring** | kulrang | qo'lni tushirasiz |

Modelga faqat **yashil bosqich** beriladi. Shuning uchun qo'lni shaklga
keltirish harakati harf deb o'rganilmaydi — bu ataylab shunday qilingan.

### Statik va harakatli belgilar

Harflar ro'yxatida ba'zilarida **`~`** belgisi bor: `H J K Z O' G' Ng`.
Bular **harakatli** harflar — ularda qo'l harakat qilishi kerak.
Ular uchun yashil bosqich uzunroq bo'ladi va "HARAKATNI BAJARING" deb yozadi.

Qolgan harflar statik — yashil bosqichda qo'lni **qotirib** turing.

---

## 4. Ekrandagi ko'rsatkichlar

Kamera ustida qo'lingizning **skeleti** chizilib turadi. Bu dastur qo'lni
ko'rib turganini bildiradi.

> **Skelet ko'rinmasa — namuna foydasiz bo'ladi.** Yorug'likni yaxshilang,
> qo'lni kamera markaziga keltiring.

Yuz yozilayotgan bo'lsa, yuzingizda ham **mayda ko'k nuqtalar** ko'rinadi.

Pastdagi ko'rsatkichlar:

- **Qo'l ko'rinadi** — yashil bo'lishi kerak. `yo'q` bo'lsa qo'l topilmayapti.
- **Yuz ko'rinadi** — so'z yozayotganda `ha` bo'lishi kerak.
- **Harakat** — statik harf uchun **yashil** (qotgan) bo'lishi kerak.
  Harakatli harf uchun yuqori bo'lishi normal.
- **Kadr / sek** — 8 dan yuqori bo'lsa yaxshi. Juda past bo'lsa boshqa
  dasturlarni yopin.
- **Yozilgan** — nechta namuna yig'ilgani.

Har yozishdan keyin jadvalda sifat ko'rsatiladi:

- **yaxshi** — hammasi joyida
- **kuchsiz** — qo'l ba'zi kadrlarda yo'qolgan yoki qotmagan
- **yaroqsiz** — ushlash bosqichida qo'l ko'rinmagan, **qayta yozing**

Xato namunani jadvaldan **o'chirish** mumkin.

---

## 5. Nimalarni yozish kerak

Shu tartibda:

### 1. 29 harf — har biridan 20-30 namuna

Har harf uchun o'ng tomonda **namuna rasmi** chiqadi — qanday shakl
kerakligini ko'rsatadi.

> Rasm o'zingiz biladigan shakldan farq qilsa — **rasmga emas, o'zingiz
> biladiganiga ishoning** va menga ayting. Rasmlar loyihada ilgari bor edi,
> ularning qayerdan olingani aniq emas.

### 2. 10 raqam (0-9) — har biridan 20-30 namuna

`bir`, `ikki`, `uch` kabi sonlarni **shu yerda** yozing. "So'zlar"
bo'limida takrorlamang — bitta imo ikki xil nom bilan yozilsa, model
chalkashadi.

### 3. So'zlar — tartib bilan

"So'zlar" bo'limida uch guruh bor, shu tartibda yozing:

| Guruh | So'zlar | Nega |
|---|---|---|
| **1** | salom, xayr, rahmat, ha, yo'q, men, sen, ona, ota, aka, opa | Ilovada bu so'zlar uchun **dars bor**, lekin hozir kamera ularni tekshira olmaydi |
| **2** | iltimos, kechirasiz, yordam, tushundim, tushunmadim, ism, nima, kim, qayer, qancha | Muloqot uchun eng kerakli |
| **3** | yaxshi, yomon, suv, ovqat, uy, maktab, ish, kasal, shifokor, telefon | Kundalik |

O'zingiz ham so'z qo'shishingiz mumkin.

> **Eng muhim qoida: kam so'zni ko'p namuna bilan.**
> 10 so'z × 30 namuna — 40 so'z × 8 namunadan ancha yaxshi. Kam namunali
> so'z modelga foyda bermaydi, faqat chalkashtiradi.

> **Ikki imo bir-biriga juda o'xshasa, menga ayting.** Masalan ikki so'zning
> qo'l shakli bir xil bo'lib, faqat yuz ifodasi bilan farq qilsa — dastur
> yuzni ham yozadi, lekin **qaysi juftliklar shunday ekanini bilmayman**.
> Bu siz biladigan, men bilmaydigan narsa.

### Yuz haqida

Dastur qo'l bilan birga **yuzni ham** yozadi: 478 nuqta, 52 ifoda
koeffitsienti va bosh holati. Nega: imo-ishora tilida grammatikaning bir
qismi yuzda — savol, inkor, bosh qimirlashi. Buni qo'l nuqtalari
o'z ichiga olmaydi.

Shuning uchun **so'z yozayotganda yuzingiz kadrda bo'lsin** va imoni
tabiiy ifoda bilan bajaring. Yuz topilmasa, so'z namunasi "kuchsiz" deb
belgilanadi.

Harflar uchun yuz ishlatilmaydi, lekin o'chirish shart emas — faqat fayl
kattalashadi. Kompyuter sekinlashsa, sozlamalarda **"Yuz yozib olinishi"**
ni `Har 3-kadrda` yoki `O'chirilgan` ga qo'ying.

**Agar internet sekin bo'lsa:** sozlamalarda "To'liq yuz to'ri" ni
o'chiring. Shunda yuz ifodasi va bosh holati saqlanadi, lekin 478 nuqta
saqlanmaydi — fayl ~20 barobar kichik bo'ladi. Nuqtalarni keyin
**videodan qayta chiqaramiz**, shuning uchun hech narsa yo'qolmaydi.

### Muhim maslahat

**Har namunada qo'lni tushirib, qaytadan ko'taring.** Bir xil pozada qotib
turib 20 marta yozish foyda bermaydi — modelga **tabiiy xilma-xillik** kerak.

Shuningdek yaxshi bo'ladi:
- kameradan masofani ozgina o'zgartirish
- qo'lni bir oz chapga/o'ngga burish
- turli yorug'likda yozish

Bu "xato" emas — aynan shu xilma-xillik modelni haqiqiy hayotda ishlashga
o'rgatadi.

---

## 6. Yuborish

**Har 50 namunada:**

1. **ZIP yuklab olish** tugmasini bosin — fayl "Yuklanishlar" papkasiga tushadi
2. Faylni bizga yuboring (sahifada manzil yozilgan)
3. Yuborilganiga ishonch hosil qilgach — **Hammasini o'chirish**
4. Yozishni davom ettirin

> **Telegramda "Fayl" sifatida yuboring**, "Rasm/Video" sifatida emas —
> aks holda Telegram siqib yuboradi va ma'lumot buziladi.

Nega bo'lib-bo'lib: hamma namuna brauzer xotirasida ham turadi, juda
ko'payib ketsa brauzer sekinlashadi va ZIP yasash yiqilishi mumkin.

### Ish bir kunda tugashi shart emas

Namunalar **kompyuteringizda saqlanadi**. Brauzerni yopsangiz ham, kompyuter
o'chsa ham yo'qolmaydi — sahifani qaytadan ochganingizda hammasi joyida
turadi va ismingiz ham o'zi yoziladi.

Shuning uchun dam olib-olib ishlang. Lekin esda tuting: **saqlanish ≠
yuborilgan**. Bizga faqat siz yuborgan ZIP yetib keladi.

> Agar sahifa "namunalar kompyuterga saqlanmayapti" deb ogohlantirsa —
> maxfiy (Incognito) oynada ishlayotgan bo'lishingiz mumkin. Oddiy oynada
> oching, aks holda sahifa yopilganda hammasi yo'qoladi.

ZIP fayl ichida:
- `dataset.json` — har kadr uchun qo'lning 21 nuqtasi va yuz ma'lumoti
- `videos/` — har namuna uchun qisqa video
- `README.txt` — qisqa ma'lumot

Uchalasi bitta `id` bilan bog'langan: `videos/<id>.webm` faylining nuqtalari
`dataset.json` da xuddi shu `id` ostida turadi.

Har ZIP taxminan 10-30 MB bo'ladi (yuz to'ri yoqilgan bo'lsa kattaroq).
Shu fayllarni yuboring.

---

## Savollar

**Video nima uchun kerak?**
Kelajakda yangi, aniqroq modellar chiqadi. Video saqlangan bo'lsa, qo'l
nuqtalarini **qaytadan** chiqarish mumkin — qayta yozish kerak bo'lmaydi.

**Videom qayerga ketadi?**
Hech qayerga. Dastur internetga hech narsa yubormaydi. Fayllar faqat
sizning kompyuteringizda, va faqat siz yuborgan ZIP bizga keladi.

**Xato qilsam-chi?**
Jadvaldan o'chirish mumkin. Lekin "kuchsiz" namunani o'chirish shart emas —
u ham ma'lumot.

**Qancha vaqt ketadi?**
Bitta namuna ~5 sekund. 29 harf × 25 namuna ≈ 1 soat, dam olib-olib.
Hammasini bir kunda qilish shart emas.
