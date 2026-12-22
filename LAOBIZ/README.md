# LAOBIZ AI HUB Pro — ພ້ອມຂຶ້ນເວັບ ແລະ ໃຊ້ໄດ້ເທິງ Android

## ໄຟລ໌ໃນໂຟນເດີນີ້

- `LAOBIZ-github-pages.zip` — **ຊອງໄຟລ໌ພ້ອມອັບໂຫຼດ** (ຂະຫຍາຍແລ້ວລາກເນື້ອໃນລົງເວັບໄດ້ເລີຍ ບໍ່ມີໂຟນເດີຊ້ອນ)
- `index.html` — ແອັບສະບັບໄຟລ໌ດຽວ (ຝັງ CSS/JS/ຟອນ/ຮູບຄົບ ເປີດໃນ Android ໄດ້ໂດຍກົງ ບໍ່ຕ້ອງໂຮດກໍ່ໄດ້)
- `.nojekyll` — ໃຊ້ກັບ GitHub Pages
- `404.html` — ໜ້າແຈ້ງ 404 ແບບ 4 ພາສາ
- `lo/`, `th/`, `en/`, `zh/` — ລິ້ງເຂົ້າແອັບແຍກພາສາ
- `languages/` — ຂໍ້ຄວາມແຍກອອກຕາມແຕ່ລະພາສາ (535 ຂໍ້ ແຖວກົງກັນທຸກພາສາ): `lo.txt`, `th.txt`, `en.txt`, `zh.txt`, `translations.json`

---

## ວິທີທີ 1 (ງ່າຍທີ່ສຸດ ບໍ່ຕ້ອງຕິດຕັ້ງຫຍັງ): Netlify Drop

1. ເປີດ `https://app.netlify.com/drop` ໃນຄອມພິວເຕີ ຫຼື ມືຖື
2. **ຂະຫຍາຍ `LAOBIZ-github-pages.zip` ແລ້ວເລືອກໄຟລ໌ ແລະ ໂຟນເດີທັງໝົດທີ່ຢູ່ໃນນັ້ນ ລາກລົງໃສ່ໜ້ານັ້ນ**
   (ຢ່າລາກໄຟລ໌ .zip ໂດຍກົງ ແລະ ຢ່າເລືອກແຕ່ `index.html` — ຕ້ອງມີ `index.html` ຢູ່ລະດັບທຳອິດສຸດພ້ອມ `.nojekyll` ແລະ ໂຟນເດີຍ່ອຍ)
3. ລໍບໍ່ເທົ່າໃດວິນາທີ ຈະໄດ້ລິ້ງແບບ `https://xxx.netlify.app/`
4. ເປີດລິ້ງນັ້ນໃນ **Chrome ເທິງ Android** → ກົດ ⋮ → **"Add to Home screen / ຕິດຕັ້ງແອັບ"** ເພື່ອໃຊ້ຄືແອັບມືຖື

ວິທີດຽວກັນໃຊ້ໄດ້ກັບ `https://pages.dev` (Cloudflare) ຫຼື Vercel ກໍ່ໄດ້.

---

## ວິທີທີ 2: GitHub Pages (ຖ້າຢາກຢູ່ GitHub ໂດຍສະເພາະ)

ສິ່ງສຳຄັນທີ່ສຸດ: **ລິ້ງ `github.com/.../blob/...` ບໍ່ແມ່ນເວັບ** ແລະ ມັກຂຶ້ນ 404. ລິ້ງເວັບຕ້ອງເປັນ `https://USER.github.io/REPO/`.

1. ສ້າງ repo ໃໝ່ → ຕັ້ງ **Public** (ຟຣີຕ້ອງ Public)
2. ອັບໂຫຼດ **ໄຟລ໌ທັງໝົດຈາກ `LAOBIZ-github-pages.zip`** ໄວ້ທີ່ **root** ຂອງ repo
   → ຕ້ອງເຫັນ `index.html` ຢູ່ແຖວທຳອິດສຸດ (ບໍ່ແມ່ນ `LAOBIZ/index.html`)
3. **Settings → Pages → Build and deployment**:
   - Source: `Deploy from a branch`
   - Branch: `main` (ຫຼື `master` ຕາມທີ່ໃຊ້ຈິງ)
   - Folder: `/(root)` → ກົດ **Save**
4. ລໍ 1–2 ນາທີ ຈະຂຶ້ນ **`Your site is live at https://USER.github.io/REPO/`** → ເປີດ **ລິ້ງ .github.io ນັ້ນ** (ຢ່າເປີດລິ້ງ blob)

ລິ້ງແຍກພາສາຫຼັງຂຶ້ນແລ້ວ: `https://USER.github.io/REPO/lo/`, `/th/`, `/en/`, `/zh/`

---

## ວິທີທີ 3: ໃຊ້ເທິງ Android ໂດຍກົງ (ບໍ່ຕ້ອງອິນເຕີເນັດ / ບໍ່ຕ້ອງໂຮດ)

`index.html` ເປັນໄຟລ໌ດຽວທີ່ມີທຸກຢ່າງຝັງຢູ່ແລ້ວ:

1. ສົ່ງ `index.html` ໄປມືຖື Android (ຜ່ານ WhatsApp / Telegram / USB / Google Drive)
2. ເປີດດ້ວຍ **Chrome** → ແອັບຈະເຮັດວຽກໄດ້ທັນທີ ແມ້ບໍ່ມີເນັດ
3. ຂໍ້ຈຳກັດເລັກນ້ອຍເມື່ອເປີດແບບໄຟລ໌ (`file://`): ຟັງຊັນ PIN ແລະ ລະຫັດເປີດສິດທີ່ໃຊ້ `crypto.subtle` ຕ້ອງການ `https:` ຈຶ່ງແນະນຳໃຫ້ໂຮດເທິງເວັບ (ວິທີ 1 ຫຼື 2) ຖ້າຈະໃຊ້ຟັງຊັນນັ້ນ

---

## ໝາຍເຫດກ່ຽວກັບ AI / OCR

ເວັບທີ່ໂຮດແບບຄົງທີ່ (GitHub Pages / Netlify / Cloudflare) ບໍ່ມີ Server ສຳລັບ `/api/...` ດັ່ງນັ້ນປຸ່ມ AI Copilot ແລະ OCR ຈະຂຶ້ນ 404 ເມື່ອໃຊ້ງານ (ຕ້ອງເຊື່ອມ Backend ເພີ່ມເອງ). ສ່ວນຂາຍໜ້າຮ້ານ / ສະແກນເຂົ້າ–ອອກ / ສາງ / ອໍເດີ / ການເງິນ / ວິເຄາະ / ການຄ້າອາຊຽນ ໃຊ້ໄດ້ປົກກະຕິເທິງ Android ທຸກຢ່າງ.
