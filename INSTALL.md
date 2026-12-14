# Ukki AI: o‘rnatish bo‘yicha qo‘llanma / Installation guide

[O‘zbekcha](#ozbekcha) · [English](#english)

---

## O‘zbekcha

Ukki AI uchrashuvlarni (o‘zbek, rus va ingliz tillarida) yozib oladi, shu kompyuterning o‘zida
matnga aylantiradi va uchrashuvdan keyin qaydlar yozadi: kelishilgan qarorlar, vazifalar, kim
nima qiladi va qachongacha.

### 1. Kompyuterga talablar

| | Kerak | Tavsiya |
|---|---|---|
| Windows | Windows 10 yoki 11, 64-bit | Windows 11 |
| Xotira (RAM) | 8 GB | 16 GB |
| Bo‘sh joy | 4 GB | 10 GB (yozuvlar uchun ham) |
| Internet | Birinchi ishga tushirishda 1,6 GB model yuklanadi | |
| Mikrofon | Istalgan (noutbukniki ham bo‘ladi) | Garnitura |

Administrator huquqi **kerak emas**: Ukki faqat sizning foydalanuvchingiz uchun o‘rnatiladi.

### 2. Yuklab olish

O‘rnatish faylini (`UkkiAI_..._x64-setup.exe`, ~150 MB) Ukki Telegram kanalidan yoki sizga
berilgan havoladan yuklab oling.

### 3. O‘rnatish

1. Faylni ikki marta bosing.
2. Windows **"Windows protected your PC"** deb ogohlantirsa: **More info** → **Run anyway**
   ni bosing. (Ukki hali raqamli imzoga ega emas, shuning uchun Windows bir marta ogohlantiradi.)
3. Ko‘rsatmalarga amal qiling. O‘rnatish ~20 soniya davom etadi.
4. Ish stolida va Start menyusida **Ukki AI** paydo bo‘ladi.

### 4. Birinchi ishga tushirish: sozlash oynasi

Ukki kompyuteringizni tekshiradi va **faqat yetishmayotgan narsalarni** ko‘rsatadi. Har birida
bitta tugma bor. Tilni yuqori o‘ng burchakda tanlang (O‘zbek / English).

**Kerakli:**
- **Nutqni aniqlash modeli (1,6 GB):** **Yuklab olish** ni bosing. Bir marta yuklanadi,
  internet tezligiga qarab 2–15 daqiqa. Uzilib qolsa, **Qayta urinish** ni bosing.
- **Mikrofonga ruxsat:** qizil bo‘lsa, **Windows sozlamalarini ochish** ni bosing va
  **"Let desktop apps access your microphone"** ni yoqing. Keyin Ukki ga qayting.
- **Claude kaliti:** qaydlarni yozish uchun kerak (5-bo‘limga qarang).

**Ixtiyoriy:**
- **Gapiruvchilarni ajratish (41 MB):** bir xonadagi uchrashuvda Speaker 1, 2, 3 ni ajratadi.
- **Telegram:** tasdiqlangan qaydlarni guruhga yuborish (6-bo‘lim).

Hammasi yashil bo‘lgach, **Ukki ni boshlash** ni bosing. Bu oynani keyin ham
**Sozlamalar → Setup check** dan ochish mumkin.

### 5. Claude kalitini olish

1. **console.anthropic.com** ga kiring (hisob oching yoki jamoa admini sizni taklif qilsin).
2. **API Keys** → **Create Key** → nom bering (masalan, "Ukki") → kalitni nusxalang.
3. Ukki da kalitni maydonga qo‘ying va **Save** ni bosing. Ukki kalitni tekshiradi (bepul).

Kalit faqat shu kompyuterda saqlanadi. **Kalitni hech kimga yubormang** va chatlarga
qo‘ymang. Bir soatlik uchrashuv qaydlari taxminan $0,10–0,30 turadi.

### 6. Telegram (ixtiyoriy)

1. Telegramda Ukki botini oching (havolani jamoa adminidan oling) va **Start** ni bosing.
2. **Request access** (ruxsat so‘rash) ni bosing. Admin so‘rovingizni tasdiqlaydi.
3. Bot sizga **bir martalik kod** yuboradi (15 daqiqa amal qiladi).
4. Ukki da: **Sozlamalar → Telegram → Sign in**, kodni kiriting.
5. **Add Ukki to your Telegram group** ni bosing, Telegram ochiladi, guruhni tanlang.

Shundan keyin uchrashuv sahifasida **Approve** → **Telegram** qaydlarni guruhga yuboradi.
(Ilovaning qolgan qismi hozircha inglizcha, shuning uchun tugma nomlari inglizcha berilgan.)

### 7. Birinchi uchrashuv

1. Chap paneldagi **Start Recording** tugmasini bosing. Til va uchrashuv turi **Auto** da qolishi mumkin.
2. Gapirayotganingizda matn jonli ko‘rinadi (kulrang so‘zlar gap tugagach qora bo‘ladi).
3. Yozishni to‘xtating (qizil tugma). Qaydlar odatda 10–60 soniyada tayyor bo‘ladi.
4. Uchrashuv sahifasida qaydlarni tahrirlang (**Edit**), **Approve** ni bosing, kerak bo‘lsa **Telegram** ga yuboring.

Onlayn qo‘ng‘iroqlar (Telegram, Google Meet, Zoom) uchun: Ukki mikrofoningizni ham,
kompyuter ovozini ham yozadi, shuning uchun qo‘ng‘iroq odatdagidek ishlayveradi.

### 8. Yangilanishlar

Ukki kuniga bir marta yangi versiyani tekshiradi. **"Update Available"** chiqsa, **View Details** →
**Download & Install** ni bosing: Ukki yangilanadi va qayta ochiladi. Uchrashuvlar va sozlamalar saqlanib qoladi.

### 9. Muammolar

| Muammo | Yechim |
|---|---|
| "Windows protected your PC" | **More info → Run anyway** |
| Model yuklanmayapti | Internetni tekshiring; github.com ochilishini tekshiring; **Qayta urinish** |
| Jonli matn chiqmayapti | Mikrofonga ruxsatni tekshiring (Sozlamalar → Setup check); to‘g‘ri mikrofon tanlanganini tekshiring |
| Qaydlar yozilmayapti | Claude kalitini tekshiring; console.anthropic.com da balans borligini tekshiring |
| Ukki sekin | Boshqa og‘ir dasturlarni yoping; 8 GB dan kam RAM da sekin bo‘lishi mumkin |

Hal bo‘lmasa, jamoa adminiga yozing: muammo va qachon bo‘lganini ayting. Yozuvlar va
transkriptlarni chatga yubormang.

### 10. O‘chirish

**Windows Sozlamalari → Ilovalar → Ukki AI → O‘chirish**. O‘chirishda **"Delete the
application data"** ni belgilasangiz, model va sozlamalar ham o‘chadi. Uchrashuv yozuvlari
(`Music\Ukki AI`) hech qachon avtomatik o‘chirilmaydi: kerak bo‘lmasa, o‘zingiz o‘chiring.

---

## English

Ukki AI records meetings (Uzbek, Russian and English), turns them into text on your own PC,
and writes notes afterwards: decisions, tasks, who does what and by when.

### 1. Requirements

| | Minimum | Recommended |
|---|---|---|
| Windows | Windows 10 or 11, 64-bit | Windows 11 |
| Memory (RAM) | 8 GB | 16 GB |
| Free disk | 4 GB | 10 GB (recordings too) |
| Internet | 1.6 GB model download on first start | |
| Microphone | Any (a laptop's own works) | A headset |

**No administrator rights needed:** Ukki installs for your Windows user only.

### 2. Download

Get the setup file (`UkkiAI_..._x64-setup.exe`, ~150 MB) from the Ukki Telegram channel or the
link you were given.

### 3. Install

1. Double-click the file.
2. If Windows says **"Windows protected your PC"**: click **More info** → **Run anyway**.
   (Ukki isn't digitally signed yet, so Windows warns once.)
3. Follow the steps. Installing takes about 20 seconds.
4. **Ukki AI** appears on the desktop and in the Start menu.

### 4. First start: the setup screen

Ukki checks your PC and shows **only what's missing**, each with one button. Pick the language
at the top right (O‘zbek / English).

**Required:**
- **Speech recognition model (1.6 GB):** click **Download**. One time only; 2–15 minutes
  depending on your internet. If it stops, click **Try again**.
- **Microphone access:** if red, click **Open Windows settings** and turn on **"Let desktop
  apps access your microphone"**, then come back to Ukki.
- **Claude key:** writes the notes (see section 5).

**Optional:**
- **Speaker separation (41 MB):** tells Speaker 1, 2, 3 apart in a room meeting.
- **Telegram:** send approved notes to a group (section 6).

When everything is green, click **Start using Ukki**. You can open this screen again any time in
**Settings → Setup check**.

### 5. Getting a Claude key

1. Go to **console.anthropic.com** (create an account, or ask your team admin to invite you).
2. **API Keys** → **Create Key** → give it a name (e.g. "Ukki") → copy the key.
3. In Ukki, paste it and click **Save**. Ukki checks the key (free).

The key is stored on this PC only. **Never send your key to anyone** or paste it into chats.
Notes for a one-hour meeting cost roughly $0.10–0.30.

### 6. Telegram (optional)

1. In Telegram, open the Ukki bot (ask your team admin for the link) and press **Start**.
2. Press **Request access**. The admin approves your request.
3. The bot sends you a **one-time code** (valid for 15 minutes).
4. In Ukki: **Settings → Telegram → Sign in**, enter the code.
5. Click **Add Ukki to your Telegram group**; Telegram opens; pick the group.

After that, on a meeting page, **Approve** → **Telegram** posts the notes to the group.

### 7. Your first meeting

1. Click **Start Recording** in the left panel. Language and meeting type can stay on **Auto**.
2. Text appears live while people talk (grey words turn black when the sentence ends).
3. Stop the recording (the red button). Notes are usually ready in 10–60 seconds.
4. On the meeting page, edit the notes (**Edit**), **Approve** them, and send them to Telegram if you like.

For online calls (Telegram, Google Meet, Zoom): Ukki records both your microphone and your PC's
sound, so just take the call as usual.

### 8. Updates

Ukki checks for a new version once a day. When **"Update Available"** appears, click
**View Details** → **Download & Install**: Ukki updates and reopens. Your meetings and settings are kept.

### 9. Troubleshooting

| Problem | Fix |
|---|---|
| "Windows protected your PC" | **More info → Run anyway** |
| The model won't download | Check the internet; check that github.com opens; **Try again** |
| No live text | Check microphone access (Settings → Setup check); check the right microphone is selected |
| No notes | Check the Claude key; check there is credit at console.anthropic.com |
| Ukki is slow | Close other heavy programs; under 8 GB RAM it can be slow |

If it's still not solved, message your team admin: say what happened and when. Don't send
recordings or transcripts in chats.

### 10. Uninstall

**Windows Settings → Apps → Ukki AI → Uninstall**. Tick **"Delete the application data"** to
also remove the model and settings. Meeting recordings (`Music\Ukki AI`) are never deleted
automatically: delete them yourself if you no longer need them.
