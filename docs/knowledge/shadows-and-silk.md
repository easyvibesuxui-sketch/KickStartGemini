# Shadows & Silk: სესიის შეჯამება

> გადაცემის დოკუმენტი AI გუნდისთვის (Paperclip). წყარო: რეპოზიტორიის ფაილები, git ისტორია და სესიის მიმდინარეობა.
> სადაც ინფორმაცია უცნობია, წერია „უცნობია“. პაროლები, ტოკენები, API გასაღებები და პირადი მონაცემები არ არის შეტანილი.

---

## 0. პროექტის ბარათი

### Repo და branch-ები
- **Repo:** `easyvibesuxui-sketch/KickStartGemini` (https://github.com/easyvibesuxui-sketch/KickStartGemini)
- **Branch-ები:** მხოლოდ ერთი გამოიყენებოდა: `claude/clever-hypatia-n5vfhv`. **ეს არის უახლესი** და ერთადერთი (ლოკალურად და `origin`-ზე).
- default branch (`main` და სხვ.): ამ სესიაში არ ჩანდა; უცნობია, არსებობს თუ არა remote-ზე სხვა branch.

### Pull request-ები
- **ღია PR-ები არ არის.** `gh api repos/easyvibesuxui-sketch/KickStartGemini/pulls?state=all` აბრუნებს `[]`-ს (არც ღია, არც დახურული).
- მომხმარებლის წესი: PR არ შეიქმნას, სანამ თვითონ არ ითხოვს.

### Live ბმულები და დიზაინი
- GitHub Pages / Vercel / Netlify: **არ არის** (არაფერი გამოქვეყნებულა).
- itch.io გვერდი, Patreon, Discord: **ჯერ არ არსებობს** (URL-ები უცნობია; `game/demo_end.rpy`-ში ცარიელია).
- Figma ფაილები / node id-ები: **არ არის** (Figma არ გამოყენებულა).

### Tech stack
- **ძრავა:** Ren'Py 8.x (Python 3). შაბლონი აღებულია Ren'Py **8.4.1** (tag `8.4.1.25072401`) წყაროდან.
- **ენა:** Ren'Py script (`.rpy`) + ჩაშენებული Python.
- **GUI:** 1920×1080, სტანდარტული Ren'Py gui შაბლონი, საკუთარი ფერებით.
- **დამხმარე ხელსაწყო:** `tools/make_gui.py` (Python 3 + Pillow), GUI PNG-ების გენერატორი.
- **პლატფორმები (მიზანი):** Windows, macOS, Linux, Android.

### გაშვება, build, ტესტი
**გაშვება (რეკომენდებული, Launcher-ით):**
1. ჩამოტვირთე Ren'Py 8.x SDK: https://www.renpy.org/latest.html
2. გაუშვი `renpy.exe` / `renpy.app` / `renpy.sh`.
3. Launcher → **Preferences → Projects Directory** → აირჩიე საქაღალდე, რომელშიც რეპოა (რეპოს მშობელი საქაღალდე).
4. პროექტების სიაში აირჩიე `KickStartGemini` → **Launch Project**.

**შემოწმება (lint):** Launcher → **Check Script (Lint)**.
**Build:** Launcher → **Build Distributions** (PC/Mac/Linux). Android: Launcher → **Android** (საჭიროებს JDK-ს და Android SDK-ს, რომელსაც Launcher თავად აყენებს).

**CLI ეკვივალენტები (ამ სესიაში არ შემოწმებულა, რადგან SDK ვერ ჩამოიტვირთა):**
```bash
# რეპოს მშობელი საქაღალდიდან, SDK-ის ფოლდერიდან გაშვებით
./renpy.sh /path/to/KickStartGemini            # გაშვება
./renpy.sh /path/to/KickStartGemini lint       # lint
./renpy.sh launcher distribute /path/to/KickStartGemini   # build
```

**GUI-ს ხელახლა გენერაცია:**
```bash
pip install pillow
git clone --depth 1 --branch 8.4.1.25072401 https://github.com/renpy/renpy /tmp/renpy-src
python3 tools/make_gui.py /tmp/renpy-src .
```
⚠️ ეს ბრძანება **გადააწერს** `game/gui.rpy`, `game/screens.rpy`, `game/options.rpy`-ს. `options.rpy`-ის ლოკალური ცვლილებები (სახელი, ვერსია, save_directory, build.classify, about ტექსტი) შემდეგ ხელით უნდა აღდგეს.

**ავტომატური ტესტები:** არ არის. თამაში **არასდროს გაშვებულა** ნამდვილ Ren'Py-ში (იხ. სექცია 5).

---

## 1. მიზანი: რას ვაკეთებდით და რატომ

**პროდუქტი:** „Shadows & Silk“, ეპიზოდური ვიზუალური ნოველა (Dark Romance / Fantasy / Mystery, Mature 18+).
- **აუდიტორია:** ინგლისურენოვანი ქალები, 21–40 წელი, აშშ და ევროკავშირი.
- **ენა თამაშში:** ინგლისური.
- **მონეტიზაცია:** უფასო დემო itch.io-ზე → Patreon ტირები → შემოსავალი Payoneer/Wise-ით ქართულ ბანკში; საქართველოს მცირე ბიზნესის სტატუსი (1% გადასახადი).

**ამ სესიის მიზნები:**
1. მომხმარებლის ბიზნეს-გეგმის (4 ნაწილად გამოგზავნილი) ანალიზი და კრიტიკული პრობლემების გამოვლენა.
2. Ren'Py პროექტის აწყობა სათამაშო პროლოგით (placeholder არტით), რომ არტი შემდეგ უბრალოდ ჩაემატოს.
3. დოკუმენტაცია: სიუჟეტის ბიბლია, არტ-ბიბლია, გეგმის რევიუ (ფინანსები, ხელსაწყოები, რისკები).
4. 2-კვირიანი სოციალური კონტენტ-გეგმა, რომ **ინვესტიციამდე** შემოწმდეს აუდიტორიის ინტერესი.
5. ეს გადაცემის დოკუმენტი.

**რატომ:** გეგმა ეყრდნობოდა ორ რამეს, რომელიც პლატფორმების წესებით დაბლოკილია (Midjourney-ით შიშველი არტი; ფასიანი NSFW თამაში itch.io-ზე), ხოლო ფინანსური პროგნოზი იყო gross და ოპტიმისტური. ამიტომ ჯერ ანალიზი, მერე მინიმალური სათამაშო ბაზა და ბაზრის იაფი ტესტი.

---

## 2. რა გაკეთდა

### ფუნქციები / ეკრანები
- **Age gate** (`label splashscreen` + `screen age_gate`): პირველ გაშვებაზე 18+ დადასტურება და content warning-ები. „Leave“ ხურავს თამაშს. დადასტურება ინახება `persistent.age_confirmed`-ში.
- **სახელის შეყვანა:** `renpy.input`, ნაგულისხმევი „Elara“, მაქს. 16 სიმბოლო.
- **პროლოგი** (`game/episodes/prologue.rpy`, ~10–12 წთ): 3 ლოკაცია (ქსოვის სახელოსნო → Castle Noctis-ის ჭიშკარი Cassian-თან → Valerius-ის ოთახი), 2 CG, 4 `menu` (ჯამში 9 არჩევანი), სიმპათიის სისტემა და flag-ები. ბოლოს „Your sister isn't dead.“ და Lyra-ს ხმა (cliffhanger).
- **სიმპათიის შეტყობინება** Telltale-ის სტილში: „Valerius will remember that.“
- **Demo end ეკრანი:** ღილაკები Patreon / Discord / itch.io (ჩნდება მხოლოდ თუ URL შევსებულია) + „Return to Main Menu“.
- **Placeholder სისტემა:** თუ PNG არ არსებობს, ჩანს ფერადი ფონი წარწერით ან Ren'Py-ის `Placeholder` ფიგურა. თამაში ბოლომდე ითამაშება არტის გარეშე.
- **მუსიკა:** `play_music()` უკრავს მხოლოდ მაშინ, თუ ფაილი არსებობს.
- **GUI:** მუქი/იისფერი თემა, ყველა საჭირო PNG (ღილაკები, slider-ები, scrollbar-ები, check/radio, save slot-ები, phone ვარიანტები) დაგენერირებულია.

### მნიშვნელოვანი ფაილები და საქაღალდეები
| გზა | დანიშნულება |
|---|---|
| `game/script.rpy` | `label start`: სახელის შეყვანა → `jump prologue` |
| `game/characters.rpy` | `Character` განსაზღვრებები (`m`, `v`, `c`, `q`, `unknown`, `thought`) |
| `game/variables.rpy` | `mc_name`, `affinity`, `flags`, `add_affinity()`, `play_music()` |
| `game/images.rpy` | ყველა `image` + `art()` / placeholder ფუნქციები |
| `game/age_gate.rpy` | 18+ ეკრანი და `splashscreen` |
| `game/episodes/prologue.rpy` | პროლოგის სცენარი |
| `game/demo_end.rpy` | დემოს დასასრულის ეკრანი, `LINKS` |
| `game/options.rpy` | სახელი, ვერსია, save dir, build კლასიფიკაცია, about |
| `game/gui.rpy`, `game/screens.rpy` | Ren'Py 8.4.1 შაბლონი, 1920×1080, საკუთარი პალიტრით |
| `game/gui/**` | დაგენერირებული GUI PNG-ები (`phone/` ჩათვლით) |
| `game/images/{bg,sprites,cg}/` | არტის ფოლდერები (ახლა მხოლოდ `.gitkeep`) |
| `game/audio/music/` | მუსიკის ფოლდერი (ახლა მხოლოდ `.gitkeep`) |
| `tools/make_gui.py` | Ren'Py gui7 გენერატორის Pillow პორტი + `generate_widgets()` |
| `README.md` | ქართულად: სტრუქტურა, გაშვება, არტის და ეპიზოდების დამატება |
| `docs/plan-review.md` | ბიზნეს-გეგმის ანალიზი, საკომისიოები, სცენარები, 90-დღიანი გეგმა, ტირები |
| `docs/story-bible.md` | სამყარო, პერსონაჟები, flag-ები, პროლოგისა და Ep 1–3-ის outline |
| `docs/art-bible.md` | ფაილების სახელები და ზომები, Midjourney workflow, SFW prompt-ები |
| `docs/content-plan.md` | 2-კვირიანი TikTok/Reels/X გეგმა და go/no-go მეტრიკები |
| `docs/knowledge/shadows-and-silk.md` | ეს დოკუმენტი |

### ბოლო commit-ები (`claude/clever-hypatia-n5vfhv`)
| hash | თარიღი | აღწერა |
|---|---|---|
| `5f886993c24678aeedc131952aed196d4d453401` | 2026-12-07 | Add two-week social content plan to test audience interest |
| `a51138fc4cf6719dec859cde9ffb5abfc3fd33dd` | 2026-10-16 | Set up Shadows & Silk Ren'Py project with playable prologue |

(ამ დოკუმენტის commit-ი დაემატება ზემოთ.)

---

## 3. გადაწყვეტილებები და მიზეზები

### ტექნიკური
- **Ren'Py და არა Unity/Godot/ვებ:** VN-ების სტანდარტი; save/load, rollback, skip, მენიუები, Android build უფასოდ, „out of the box“. ჟანრის მოთამაშეები მას იცნობენ. Patreon-ზე 18+ patch-ის გავრცელება მარტივია. (მომხმარებელმა იკითხა „Ren'Py რად მინდა?“, ეს იყო პასუხი.)
- **Placeholder-first არქიტექტურა (`art()`):** სცენარი და ლოგიკა არტზე ადრე მზადდება. PNG-ის ჩაგდება სწორი სახელით საკმარისია, კოდის ცვლა საჭირო არ არის.
- **ყველა ცვლადი `default`-ით:** save/load და rollback-ის სისწორისთვის.
- **ეპიზოდები ცალკე ფაილებში** (`game/episodes/`): ეპიზოდური გამოშვებისთვის.
- **GUI Pillow-ით:** renpy.org ამ გარემოდან დაბლოკილი იყო (proxy 403), ამიტომ Launcher-ის GUI გენერატორი პორტირდა Pillow-ზე GitHub-ის წყაროდან.
- **`build.classify`:** `docs/**`, `*.md`, `tools/**` არ შედის build-ში; სურათები/აუდიო არქივში (`archive`).
- **Age gate ყოველთვის** (არა მხოლოდ 18+ patch-ში): itch.io-ს და აუდიტორიის მოთხოვნა, ასევე სამართლებრივი სიფრთხილე.
- **მომხმარებლის ორიგინალი ხაზები შენარჩუნდა** პროლოგში (Valerius-ის სცენა, `step_closer` / `demand_truth` არჩევანი).

### ბიზნესი და კონტენტი
- **ჰიბრიდული მოდელი (შემოთავაზებული, მომხმარებელს ბოლომდე არ დაუდასტურებია):** საჯარო თამაში SFW-sensual (itch.io/Steam/TikTok-ისთვის უსაფრთხო) + 18+ patch Patreon-ზე (შიშველი CG-ები). მიზეზი: itch.io-მ 2025 ივლისში ფასიანი/donation NSFW თამაშები deindex-ში გაიტანა (უფასოები აღადგინა); Midjourney მხოლოდ SFW-ია; სოციალურ ქსელებში 18+ არ გავა.
- **ჯერ ბაზრის ტესტი, მერე ხარჯი:** 2-კვირიანი კონტენტ-გეგმა თამაშის გარეშე (art + hook-ები), რომ გაიზომოს ინტერესი ($65–95/თვე ხარჯამდე).
- **ფინანსები net-ში:** Patreon 10% (ახალი creator-ებისთვის 2025-08-04-დან) + ~2.9% + $0.30 დამუშავება. Net: $3→$2.31, $5→$4.06, $10→$8.41, $20→$17.12.
- **შემოთავაზებული ტირები:** Free / Moonsilk $5 / Shadow Court $10 / Inner Sanctum $20 (დეტალები: `docs/plan-review.md`).
- **18+ არტის ხელსაწყოები (არჩევანი ღიაა):** ლოკალური Stable Diffusion (ComfyUI/Forge, Illustrious/Pony SDXL + პერსონაჟის LoRA), NovelAI (~$25/თვე), Grok Imagine (SuperGrok ~$30/თვე; მოდერაცია არასტაბილურია), დაქირავებული მხატვარი. Midjourney რჩება SFW არტისთვის.

### მომხმარებლის წესები და პრეფერენციები
- კომუნიკაცია **ქართულად**; კოდი, ფაილები, branch-ები, პროდუქტის სახელები ინგლისურად.
- თუ მასალას ნაწილებად აგზავნის, **არ დაიწყო**, სანამ ყველაფერს არ გამოგზავნის.
- ჯერ **ანალიზი და შეთავაზება**, მერე აწყობა.
- ყოველ ცვლილებაზე **commit და push** მიმდინარე branch-ზე; ცვლილებები უჩუმრად არ დატოვო (ერთხელ დავწერე ფაილი commit-ის გარეშე და მომხმარებელმა იკითხა „აქ რა ხდება?“).
- **PR არ შექმნა**, თუ არ ითხოვს.
- commit-ებში და კოდში მოდელის ID არ ჩაიწეროს.
- კონტენტი: „უხეში პორნოგრაფიის გარეშე“, მაგრამ 18+ CG-ებში სიშიშვლე სურს.
- **შეზღუდვები, რომლებიც AI-მ დაიცვა და გუნდმაც უნდა დაიცვას:** ყველა პერსონაჟი ზრდასრულია (ასაკები story-bible-შია); რეალური ადამიანების სახეები არ გამოიყენება; AI-მ არ წერს ექსპლიციტურ სექს-სცენებს (ამას ავტორი ან სხვა წყარო წერს).

---

## 4. ტექნიკური დეტალები

### არქიტექტურა / ნაკადი
```
splashscreen (age_gate) → main menu → start (სახელი) → prologue → demo_end → main menu
```
- `label splashscreen`: თუ `persistent.age_confirmed` არ არის True, `call screen age_gate`. False-ზე `renpy.quit()`.
- `label prologue` → ბოლოს `jump demo_end`.
- `label demo_end`: `window hide`, `call screen demo_end`, `return`.

### მონაცემები / მდგომარეობა
- `default mc_name = "Elara"`
- `default affinity = {"valerius": 0, "cassian": 0}`
- `default flags = set()`
- `add_affinity(who, amount=1)`: ზრდის ქულას და აჩვენებს `renpy.notify(...)`.
- **პროლოგის flag-ები:** `lied_to_cassian`, `stepped_closer`, `demanded_truth`, `pulled_away`, `touched_shadow`, `bargained_hard`.
- **პროლოგის მენიუები:**
  1. ჭიშკარი: სიცრუე (`lied_to_cassian`) / სიმართლე (+1 cassian)
  2. ოთახი: „Step closer“ (+1 valerius, `stepped_closer`) / „Demand the truth“ (`demanded_truth`)
  3. ჩრდილი: გაწევა (`pulled_away`) / გაუნძრევლად დგომა (+1 valerius) / შეხება (+2 valerius, `touched_shadow`)
  4. გარიგება: „One truth now“ (`bargained_hard`, +1 valerius) / „Seven nights“

### პერსონაჟები (`game/characters.rpy`)
| ცვლადი | სახელი | ფერი |
|---|---|---|
| `m` | `[mc_name]` (Elara) | `#e8c37a` |
| `v` | Valerius | `#b48ad6` |
| `c` | Cassian | `#7fa6d9` |
| `q` | Queen Isolde | `#c96a6a` |
| `unknown` | ??? | (ნაგულისხმევი) |
| `thought` | (უსახელო, დახრილი) | ტექსტი `#d9cfe0` |

### სურათები (`game/images.rpy`)
- ფონები 1920×1080: `bg weaver_shop`, `bg castle_gate`, `bg castle_hall`, `bg castle_bedroom` → `images/bg/bg_<name>.png`
- Sprite-ები: `valerius neutral|smirk|cold|surprised|soft`, `cassian neutral|smile|serious` → `images/sprites/<char>_<expr>.png`
- CG 1920×1080: `cg prologue_shadow`, `cg prologue_close` → `images/cg/cg_<name>.png`
- დეტალური ზომები და prompt-ები: `docs/art-bible.md`.

### Design tokens (`game/gui.rpy`)
| token | მნიშვნელობა |
|---|---|
| `gui.accent_color` | `#b07cc6` |
| `gui.hover_color` | `#d0b0dd` |
| `gui.muted_color` | `#46324f` |
| `gui.hover_muted_color` | `#6a4a77` |
| `gui.idle_color` | `#888888` |
| `gui.text_color` | `#ffffff` |
| ფონი (boring) | `#0a0610` |
| მენიუ | `#3b3040` |
| სათაური | `#d980ff` |
| insensitive | `#8888887f` |
- რეზოლუცია 1920×1080 (gui scale 1.5). შრიფტი: Ren'Py-ის ნაგულისხმევი `DejaVuSans` (საკუთარი შრიფტი ჯერ არ არის).

### კონფიგურაცია (`game/options.rpy`)
- `config.name = _("Shadows & Silk")`
- `config.version = "0.1.0-demo"`
- `build.name = "ShadowsAndSilk"`
- `config.save_directory = "ShadowsAndSilk-1792152779"` (**არ შეცვალოთ** გამოშვების შემდეგ, თორემ მოთამაშეების save-ები დაიკარგება)

### ინტეგრაციები
- გარე სერვისებთან კოდში ინტეგრაცია **არ არის**. მხოლოდ `OpenURL` ღილაკები `demo_end.rpy`-ში (`LINKS`, ჯერ ცარიელი).
- ანალიტიკა, DRM, Patreon API: არ არის.

---

## 5. რა დარჩა და ცნობილი პრობლემები

### ცნობილი პრობლემები / რისკები
1. **თამაში ნამდვილ Ren'Py-ში არასდროს გაშვებულა.** შემოწმდა მხოლოდ საკუთარი სტატიკური სკრიპტით (label-ები, image-ები, Python-ის კომპილაცია). **პირველი ნაბიჯი:** SDK-ში Launch და Lint.
2. პროლოგი ~10–12 წთ-ია; მიზანი 20 წთ.
3. **არტი და აუდიო არ არის:** ყველგან placeholder-ია.
4. `game/demo_end.rpy`-ში Patreon/Discord/itch URL-ები ცარიელია, ამიტომ ღილაკები არ ჩანს.
5. შრიფტი ნაგულისხმევია (DejaVuSans); სჭირდება ჟანრული შრიფტი (OFL ლიცენზიით).
6. გამოუყენებელი რესურსები: `bg castle_hall`, `valerius surprised`, პერსონაჟები `q` და `unknown` (Ep 1-ისთვისაა გათვლილი).
7. **18+ patch მექანიზმი და in-game 18+ toggle არ არის იმპლემენტირებული.**
8. `docs/plan-review.md` ჯერ არ ასახავს ჰიბრიდულ მოდელს და Grok-ის ვარიანტს.
9. `tools/make_gui.py` გადააწერს `options.rpy`-ს (იხ. სექცია 0).
10. გადასამოწმებელი ფაქტები: საქართველოს მცირე ბიზნესის 1% (500k ლარამდე) ამ შემოსავლის ტიპზე; Wise-ის ხელმისაწვდომობა საქართველოში; Patreon-ის AI-კონტენტისა და 18+ წესები; itch.io/Steam/TikTok-ის AI disclosure; Suno/ElevenLabs-ის კომერციული უფლებები (მხოლოდ ფასიან პლანზე).

### დაუმთავრებელი სამუშაო (შემოთავაზებული, მომხმარებელს არ დაუდასტურებია)
- 18+ patch მექანიზმი + toggle თამაშში; `plan-review.md`-ის განახლება ჰიბრიდზე და Grok-ზე.
- Grok prompt-ები + ვიდეო-CG-ის მხარდაჭერა (`Movie` displayable).
- კონტენტ-გეგმის ტელეფონზე მოსახერხებელი გვერდი.
- პროლოგის გაფართოება 20 წთ-მდე **ან** Episode 1-ის დაწერა (outline: `docs/story-bible.md`).
- არტის წარმოება `docs/art-bible.md`-ის მიხედვით; მუსიკა.
- itch.io გვერდი, Patreon, Discord; W-8BEN ფორმები itch.io-ზე და Patreon-ზე.

### მომხმარებლის ღია კითხვები / გადასაწყვეტი
- ადასტურებს თუ არა **ჰიბრიდულ მოდელს** (SFW საჯარო + 18+ patch Patreon-ზე)?
- 18+ არტის ხელსაწყო: **Grok vs ლოკალური Stable Diffusion vs NovelAI vs მხატვარი**?
- გავაკეთოთ თუ არა patch + 18+ toggle ახლა?
- შემდეგი: პროლოგის გაფართოება თუ Episode 1?
- Patreon/Discord/itch.io URL-ები (როცა შეიქმნება).
- მომხმარებელმა იკითხა „რამდენად რეალურია ფულის შოვნა?“. პასუხი: შესაძლებელია, მაგრამ კონსერვატიული სცენარით პირველ თვეებში ~$95–385/თვე net (15–60 patron); ~$1,950 net მხოლოდ ~300 patron-ზე, რაც 6–12+ თვე თანმიმდევრულ გამოშვებებს მოითხოვს.

---

## 6. ტერმინები და ბიზნეს-ლოგიკა

### სამყარო (`docs/story-bible.md`)
- **Morvane:** სამეფო. **Veil:** დედაქალაქი. **Castle Noctis:** Valerius-ის ციხე-სიმაგრე.
- **Moonsilk:** მაგიური ქსოვილი; მთავარი გმირის ხელობა და სიუჟეტის ღერძი.
- **ჩრდილის წყევლა:** Valerius-ის ჩრდილი ცოცხალია და ემოციებზე რეაგირებს.
- **შუაზამთრის მასკარადი (Midwinter masquerade):** ყოველწლიური მეჯლისი, რომელსაც Isolde მართავს; ერთი წლის წინ იქ გაქრა Lyra. Episode 3-ის („The Masquerade“) მთავარი მოვლენა. გარიგებით MC მასკარადისთვის ნიღაბს კერავს.

### პერსონაჟები (ყველა ზრდასრული)
- **Elara Vane** (MC, 24): მქსოველი, სახელი იცვლება მოთამაშის მიერ.
- **Valerius Noctis** (29): გვირგვინის პრინცი, „ჩრდილის პრინცი“, romance ხაზი №1; იცის, რომ Lyra ცოცხალია და ჩრდილშია გამოკეტილი.
- **Cassian Rhee** (31): სამეფო გვარდიის კაპიტანი, თბილი romance ხაზი №2; მასკარადის ღამის ჩანაწერები დედოფლის ბრძანებით „დაკარგა“.
- **Queen Regent Isolde** (46): ანტაგონისტი, Valerius-ის დედინაცვალი; წყევლით ინარჩუნებს ტახტს.
- **Lyra Vane** (21): MC-ის და, ერთი წლის წინ გაქრა; მისი ხმა პროლოგის cliffhanger-ია.

### თამაშის მექანიკის ტერმინები
- **Affinity:** სიმპათიის ქულა თითო romance ხაზზე; განსაზღვრავს ფინალებსა და ექსკლუზიურ სცენებს.
- **Flags:** სიუჟეტური არჩევანის ჩანაწერები (`set`), შემდეგ ეპიზოდებში გამოიყენება.
- **CG:** სრულეკრანიანი ილუსტრაცია მნიშვნელოვან მომენტზე.
- **Sprite:** პერსონაჟის ფიგურა გამომეტყველებით.
- **Placeholder:** დროებითი გამოსახულება, სანამ არტი არ არის.
- **18+ patch:** ცალკე ფაილი (Patreon-ზე), რომელიც SFW ვერსიაში 18+ CG-ებს რთავს (ჯერ არ არის).

### ბიზნეს-ლოგიკა
- **ძაბრი (funnel):** TikTok/Reels/X → itch.io უფასო დემო → Discord → Patreon.
- **Patreon ტირები** (`docs/plan-review.md`): Free (საჯარო ვერსია) / **Moonsilk $5** (early access ეპიზოდებზე, Discord-ის როლი, თვიური wallpaper) / **Shadow Court $10** (+ HD არტ-პაკი, სენსუალური და არაექსპლიციტური, ბონუს სცენები, კულისები) / **Inner Sanctum $20** (+ ხმის მიცემა სიუჟეტზე, სახელი ტიტრებში, სცენარის ნაწყვეტები). $3-ის ტირი უარყოფილია: საკომისიო ~23%-ია. ჰიბრიდული მოდელის დადასტურების შემთხვევაში 18+ patch რომელიმე ტირს დაემატება (უცნობია, რომელს).
- **საკომისიოები:** Patreon 10% + ~2.9% + $0.30; itch.io-ს Payoneer გადარიცხვა $3 + მაქს. 2%.
- **ხარჯები:** ~$65–95/თვე (ხელსაწყოების გამოწერები).
- **Go/no-go:** მე-14 დღეს კონტენტ-გეგმის მეტრიკები (🔴/🟡/🟢 ზღვრები `docs/content-plan.md`-ში) წყვეტს, ღირს თუ არა არტში და გამოშვებაში ინვესტიცია.
- **სამართლებრივი:** W-8BEN (itch.io, Patreon); AI disclosure itch.io/Steam/TikTok-ზე; age gate; მხოლოდ ზრდასრული პერსონაჟები; რეალური სახეების გარეშე.
- **AI ხელსაწყოები:** Midjourney (SFW, `--niji 6` + `--cref`; V7-ში `--oref`; stealth მხოლოდ Pro-ზე), Grok Imagine (xAI-ის FAQ-ით output მომხმარებლისაა, კომერციული გამოყენება დაშვებულია), Suno/ElevenLabs (კომერციული უფლება მხოლოდ ფასიან პლანზე).
