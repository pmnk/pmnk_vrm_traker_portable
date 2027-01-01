# PIM Tracker — User Manual (Portable Edition)

> **PIM Tracker is the new name of VRM Tracker** since version 0.2.7. It is the same program and it keeps your settings. The file is still called `vrm_traker.exe`.

> 🌐 **Language / Idioma:** [Español](../README.md) · **English** · [日本語](MANUAL.ja.md) · [简体中文](MANUAL.zh.md)  
> Created by **pmnk** • Twitch: [twitch.tv/thepmnk](https://www.twitch.tv/thepmnk)  
> Official site: [pmnkvt.com](https://pmnkvt.com) • Portable downloads: [github.com/pmnk/pmnk_vrm_traker_portable](https://github.com/pmnk/pmnk_vrm_traker_portable)  
> Visual guide with screenshots: **[pmnkvt.com/guide](https://pmnkvt.com/guide?lang=en)**

**PIM Tracker** is a native **Windows 10/11** desktop app written in Rust that animates **3D `.vrm` avatars** (VRM 0.x & 1.0), **layered 2D `.pmnk` avatars** made with PIM RIG2D, and **mic-reactive PNGTubers** (PNG, animated GIF, WebP, and frame sequences) — **100% standalone** (no Python, Unity, or external runtimes). All trackers (camera, hands, mouse-guide, physics) start **off by default** so you enable only what you use.

---

## 1. Download, Portable Setup & Updates

1. Download **`VRM-Traker-v0.3.0-con-clave.zip`** from [pmnkvt.com](https://pmnkvt.com) or the portable repository. It has a password so antivirus does not block the download: **`pmnk123`**.
2. Extract the folder anywhere with write access (for example `C:\VRM-Traker\`) and run **`vrm_traker.exe`**.
   - Single-instance protection: launching `vrm_traker.exe` when already open automatically brings your existing window to the front instead of opening duplicates.
   - If Windows SmartScreen displays *"Windows protected your PC"* on first run, click **More info → Run anyway**.
3. To update without losing settings, go to **Settings → Updates → Check for updates**. Your `data/` folder (models, `.vrma`, Twitch rules, and custom languages) is preserved intact. The app also checks on startup: a red dot on **Settings** means there is a new version. Nothing is installed unless you ask.
   - The program, the languages and the tracking models are replaced. If something fails, you keep the version you had. *(Up to 0.1.8 the button only renewed the languages: it works from 0.1.9, also when updating from an earlier version.)*
   - **If your antivirus blocks the program:** do not open it. Check that you downloaded it from pmnkvt.com or the official GitHub and tell us at [pmnkvt.com/feedback](https://pmnkvt.com/feedback). To restore it, copy the latest version over your folder: `data/` is kept.

| File / Folder | Purpose |
|---|---|
| `vrm_traker.exe` | Native Windows 64-bit executable. |
| `portable.flag` | Keeps all user data inside `data/` next to the `.exe`. |
| `tracking_models/` | MediaPipe ONNX models (478-pt face, expressions, 33-pt body and 21-pt hands) and ONNX Runtime. |
| `locales/` | Built-in languages (`es.json`, `en.json`, `ja.json`, `zh.json`). |
| `data/config/` | Your settings, `.vrm`/`.vrma` paths, custom dance names, and Twitch rules (`config.json`). |
| `data/languages/` | Custom `.json` translations you import. |

---

## 2. Home Dashboard & 3D Avatar Window Controls

- **Control Panel (`Home`):** opens maximized, with 1-click controls for your avatar, camera, microphone, OBS output, Twitch, and quick poses.
- **Top bar:** drag it to move the window. The language menu is on the right, next to the minimize, maximize and close buttons.
- **How it works:** every part of the menu has this button at the top, next to the language. It shows three short steps and a link to the [full guide](https://pmnkvt.com/guide). It starts open; close it and it stays closed until you click it.
- **Theme:** in **Settings → Theme** you choose the colors of the panel and of the avatar bar: Neon, Pure black, Mint, Sunset, Sakura or Light. In **My theme** you pick two colors and a light or dark background, and the app adjusts the rest so everything stays readable. **Copy code** turns your theme into a short text: whoever pastes it gets your colors. Your character and OBS do not change.
- **Avatar Window (3D):** independent window ready for your desktop or OBS capture (not forced always-on-top by default; toggleable in **Appearance → Window**). With two monitors it opens on the other one, so the panel does not cover it.

| Action in Avatar Window | How to do it |
|---|---|
| **Orbit camera** | Left-click drag *(borderless mode: right-click drag)* |
| **Pan character (X / Y)** | Right-click or middle-click drag |
| **Zoom in / out** | Mouse wheel *(extended up to 14 m for tall models)* |
| **Move 3D virtual keyboard** | `Shift` + left-click drag while the 3D desk is visible |
| **Zoom the “Hand view”** | Mouse wheel over the frame *(when zoomed in, drag to choose which part you see)* |
| **Load `.vrm` or `.vrma`** | Drag & drop onto either window |

---

## 3. Avatars: 3D (`.vrm`), 2D (`.pmnk`) & PNGTuber

Each kind has its own tab and remembers what you were using. Looking at a tab does not change your character: it changes when you click **Use** or open a file. You can also switch from **Home**.

- **3D Avatars (`Avatars → 3D .vrm`):** click **`+ Add .vrm avatars...`** or drag & drop. Zero file duplication (only original paths are saved) with automatic thumbnails and **Cards / List** views.
> **The app shows what works with your avatar.** With a 2D or PNGTuber avatar you will not see hands, dances, poses, hair physics or 3D lighting: a small note says what is 3D only. Everything comes back when you load a `.vrm`, and your settings are kept.

- **Layered 2D Avatars (`Avatars → 2D (.pmnk)`):** drawings in motion made with **PIM RIG2D**, my other free app: [pmnkvt.com/rig2d](https://pmnkvt.com/rig2d). Click **Open .pmnk model…** or drop the file on the window.
  - **Moves with** the **Camera**, the **Mouse** or both: the camera leads while it can see your face. The mouth also follows the microphone.
  - **Expressions:** Normal, Happy, Angry, Sad and Surprised, with a click, a key or a Twitch redeem. With the camera on, your own expressions move the face too.
  - **Size and movement:** set the size, center it and choose whether it breathes or dims when you are quiet.
  - **This model’s actions:** if its author added their own in PIM RIG2D's Advanced mode, they show up by name. Click to turn one on or off, or leave it halfway with the slider.
  - **Colors:** in **Appearance → Colors** you can change the hair, eyes, skin, face or clothes separately, or everything at once. It is saved for that model and its file is not modified. With a PNGTuber, it changes every picture in the profile.
  - **Model details** shows who drew it and what you may do with it. If you save it again in PIM RIG2D, it updates here by itself.
- **PNGTuber Mode (`Avatars → PNGTuber (PNG)`):** built for mic-only streamers — load **1, 2, or 4 images** (*Silent*, *Talking*, *Blink Silent*, *Blink Talking*) in **PNG, JPG, animated GIF, or animated WebP**, or drop a **multi-frame PNG sequence** driven by **FPS loop** or **microphone volume levels**. Includes hop bounce, squash & stretch, breathing, shout shake, silent dimming, optional mouse tilt, custom states with global hotkeys, 60 FPS transparent background OBS output, and 1-click Twitch triggers (even temporary `3D ↔ PNG` switches).

---

## 4. AI Camera, Mouse Head Guide, Phone & Microphone

- **AI Face Tracking (478 pts) & Privacy:** in **Camera & Voice → Camera**, your real webcam video is hidden by default (only the 3D face mesh is displayed). Look straight ahead with a relaxed face and click **Center my face** to calibrate `0°` and your expressions. You can disable camera eye-blink tracking if you wear glasses or stream in low light. The preview shows the **real FPS** of your webcam. Below 25, add light: tracking will be smoother.
- **The camera does not turn on by itself** when you open the app. If you want it to, tick **Auto-start camera on launch**.
- **Your facial expressions** (on by default): the character smiles, gets angry, looks sad or acts surprised along with you, and its mouth copies the shape of yours. It also works with your phone as the camera.
  - **Strength:** raise it if the character barely reacts; lower it if it overdoes it.
  - **If it makes a face you are not making**, relax your face for a second and click **Center my face**: that is how the program learns what your resting face looks like.
  - **Check it** in **Advanced options & telemetry**: there is one bar per expression.
  - Your `.vrm` model must include those expressions. If one is missing, that part does not change.
- **Mouse Head Guide (when camera is off):** if camera tracking is off or no face is detected, the avatar smoothly turns its head toward your mouse cursor (configurable in **Camera** and **Expressions**).
- **Your phone as the camera:** it works like a webcam and moves the character's face, arms and hands. The picture goes straight to your PC, over your network or the USB cable, never through the internet.
  1. On the PC, open **Camera & Voice → Phone** and click **Connect phone**. You will see four digits and your PC's IP.
  2. On a phone with Android 8 or later, install the **PIM Tracker Camera** app from [pmnkvt.com/phone](https://pmnkvt.com/phone) or with the QR code in the program. The app only connects the camera: without PIM Tracker open on the PC it does nothing.
  3. Connect the phone to the Wi-Fi of the same router as your PC. The PC can be on a network cable. Open the app and type the four digits: it only asks the first time.
  4. Stand the phone in front of you at face height and keep the app open.
  - **App buttons:** **Mesh only** hides your picture on the phone and leaves the lines of your face, arms and hands. **Switch** changes between the front and rear cameras. **Dim** turns the screen almost black while the camera keeps going. The **globe** button changes the app’s language: English, Spanish, Japanese or Chinese.
  - **iPhone, or without the app:** in the program, open **iPhone, or without installing the app: use the browser** and scan that QR code. The browser will warn that the connection isn't private. That's expected: your own PC creates the certificate.
  - **Showing the panel on stream?** Click **Hide IP**, next to the IP: it appears as `x.x.x.x` across the program, and the QR code that contains it is covered. The phone connects as usual, and **Copy** still copies the real IP.
  - **Over a USB cable, without Wi-Fi:** tap **Use the USB cable** in the app and follow the steps. The phone shares its internet with the PC through the cable, and the app finds the PC that way. If you plug it in while the camera is running, it switches to the cable by itself. With the phone's Wi-Fi off, the PC may use your mobile data.
  - **Can't find the PC?** If Windows asks whether PIM Tracker can use the network, click **Allow**. If the panel shows a red warning, Windows is blocking the connection: the button in the warning opens the list where you allow it. Check that the phone isn't on a guest network. If that doesn't help, tap **Type the PC's IP** in the app; the panel shows one IP for each connection of the PC (cable, Wi-Fi or USB). If they are hidden, click **Show IP** first.
  - **If you already use a face capture app** (**iFacialMocap** or **Waidayo**): choose it in **App / Protocol** on the second card, click **Start connection** and type the IP shown there into the app. In iFacialMocap it goes in **Destination IP address**, without the port; you can also type the phone's IP in the panel. The app sends only facial gestures. If something fails, the panel says why.
  - Apps that add a camera to Windows, such as **Iriun** or **Camo**, and the OBS Virtual Camera are chosen in the **Camera** tab.
- **Microphone Lip-Sync (A/I/U/E/O):** in **Mic & Mouth**, tune volume, noise gate (yellow line), and max mouth opening for natural speech.

---

## 5. 3D Hand Tracking & Dances (`.vrma`)

- **Hand modes (`Hands & Dances → Hand Tracking`):**
  - **Keyboard + Mouse:** shows a 3D keyboard and mouse in front of the avatar in the **Relaxed Stand**, **Seated (Desk)** and **Seated Relaxed** poses. As you type, each key is pressed by the finger it belongs to and lights up; with the mouse, the index and middle fingers press the buttons. The keyboard has 61 keys and follows the position of yours, so it works with any language layout. F1 – F12, the number pad and the arrow keys move the hands too. Adjust height, distance, tilt, and separate keyboard/mouse sizes. In **Camera & Voice → Phone** choose whether the keyboard, mouse or an **Xbox-compatible controller** moves the hands.
  - **Controller:** when you connect an Xbox-compatible controller, the avatar puts the keyboard and mouse away and holds a 3D controller, moving the sticks and pressing the buttons and triggers with you. Unplug it and the keyboard and mouse come back. Adjust its size (0.8x – 1.4x), height, distance and tilt in **Hands & Dances**. It shows in the same poses as the keyboard, and not while dancing. PlayStation and Switch controllers need a program that makes them look like an Xbox one.
  - **Hand view:** a small frame in one corner shows the hands from above, with the keyboard or controller, while your character keeps facing front. It shows in OBS too. Turn it on in the avatar bar or in **Appearance → Poses & Framing → Hands seen from above → Over the character**, where you choose the corner and the size (25 – 70%). It is off by default, and it hides during dances and in poses without a keyboard or controller.
    - **Zoom in or out** (50 – 300%) with the mouse wheel over the frame. When zoomed in, drag to choose which part you see. The keyboard and the controller each keep their own zoom, and there are sliders in **Appearance → Poses & Framing** and under the **Camera** button of the avatar bar.
    - **Separate, in OBS:** the hands get their own address, so you can place them anywhere in your scene. Steps in section 8.
  - **Colours:** at the end of **Hands & Dances → Hand Tracking** you choose those of the keyboard and mouse (body, keys and lights) and those of the controller (body, grips, sticks and lights). The A, B, X and Y buttons keep their own. **Reset colors** brings back the originals.
  - **Webcam Hands:** your avatar copies your whole arms in front of the webcam: shoulders, elbows, wrists, palm rotation and 21 points per hand. It works in every pose; while dancing, the dance takes over. If your hands leave the picture, the avatar eases back to its pose.
    - **Sit** so that your shoulders and, if possible, your elbows are in view. Your whole body does not need to be visible.
    - **Check it** in the frame on that same page or in the preview in **Camera & Voice → Camera**: both draw your arms live.
    - **If it feels slow,** look at the FPS shown in the preview. In low light many webcams drop from 30 to 15 FPS and all tracking feels slower: add light in front of you.
    - **If fingers get lost,** move closer: from far away with your hands edge-on, the arm is followed but the fingers are not.
  - **Disabled:** relaxed hands matching your selected pose.
- **Rhythmic Dances & `.vrma` (`Dances & Animations`):**
  - **8 built-in dances recorded from real people:** Macarena, Salsa, Twist, Cabbage Patch, Charleston, Chicken Dance, Indian Dance and Free Dance. Adjust their **Speed** (0.5× – 1.5×), their **Dance energy** and whether they loop.
  - **A dance you start here stops when you leave the tab.** To keep it going while you use other parts of the app, start it from **Twitch → Launcher** or with a redeem.
  - Twitch rules that used the dances from 0.2.4 or earlier keep working: each one now starts one of these.
  - **Import & rename `.vrma` dances:** adding a `.vrma` file prompts you for a custom name (defaulting to the file name instead of generic `"Animation"`), and you can click **Rename** anytime on any saved dance.
  - **Automatic dance camera position:** configure a default or per-dance camera framing (*Full Body*, *Bust*, *Face*, or **Capture current position**). When the dance ends, the camera smoothly returns to your pre-dance position.
  - PIM Tracker never starts dancing automatically on launch.

---

## 6. Appearance, clothes, skin and poses

The **Appearance** section shows the tabs that work with your avatar:

- **Lighting** (3D only): 4 presets (*Natural Anime*, *Warm*, *Neon Gamer*, *Soft Pastel*) plus light direction, fill light, toon shadows, rim glow, ground shadow, exposure, and saturation.
- **Eyes & Textures** (3D only): change the eyes, face, hair, skin or clothes of your model. Changes are saved separately for each model and your `.vrm` file is never modified.
  - **Skin:** six styles (*Porcelain*, *Rosy*, *Made up*, *Natural*, *Freckled* and *Dewy*) with blush, lips, contour, freckles and pores, each with its own slider. The studio light gives the whole character a soft light; you can also keep the one from **Lighting**. **As in the model** removes everything.
  - **Glow** (`0 – 1.5`) turns on a light of its own with a halo, ideal for the eyes, and it can rise and fall by itself. **Brightness**, **Saturation** and **Tint** change the color.
  - **Textures:** click **Save texture…** to export the artwork as PNG, paint it in your own program and load it with **Change image…** (PNG, JPG or WebP). Do not move that file afterwards: the app reads it from where you saved it.
  - **Name:** give a texture one (for example “Streaks”) so you can pick it in Twitch redeems. Textures that share a name change together, in other models too.
  - **Remove with the “Go bald” redeem:** shown for hair textures. Untick it if that texture is a hat, ears or an ornament.
  - **Reset whole model** brings back its original look.
- **Physics** (3D only): everything that moves on its own.
  - **Clothes that move for real:** the model’s clothes hang, wrinkle and bump into the body. Off by default, because it uses more CPU: on an 8-core one, about 3% on **Normal** and 9% on **Fine**. Only the parts whose name says they are clothes move; in **Garments** you choose which ones and what fabric each one is (cotton, knit, denim, silk, leather or nylon).
  - **Calculate with:** the **CPU** leaves the graphics card free for your game. With the **Graphics card**, what the clothes use on the CPU drops to almost half; if your game already has it at its limit, it may lose a few frames.
  - **With the mouse, on the clothes:** in the avatar window, click and drag to **pull them** or **pour water**. **Move the camera** leaves the mouse as usual.
  - **It can tear:** pull hard and the fabric opens. It never opens on the chest or the hips. **Mend the clothes** makes them like new, and with **It mends itself** the tears close little by little.
  - **Water:** **Bucket of water** (30 to 1000 ml, in a different place each time), **Rain** and **Dry**. Wet clothes turn darker, drip and dry on their own in the minutes you choose.
  - **Natural body physics & motion:** shoulders and spine follow the head, with breathing and weight shifts.
  - **Hair & cloth physics (SpringBone + Collisions):** optional, for **VRM 0.x & 1.0** models that include those bones. When you open a model, the app measures the shape of its body so hair, clothes and arms go through it less. Smoothness: `0.25 – 1.80`.
- **Colors** (2D and PNGTuber): brightness, saturation and tint of the drawing, as explained in section 3.
- **Background:** put something behind your character. The 3D model and the 2D image each have their own.
  - **Pick one of the 8 included** or load yours with **Add file…**, or by dragging it onto this tab. Do not move that file afterwards: the app reads it from where it is.
  - **Formats:** PNG, JPG, WebP, BMP and HDR images; animated GIF and WebP; and MP4, MOV, MKV, WebM, WMV and AVI videos, without sound. In 3D only, also 360° photos and videos and GLB or glTF scenes.
  - **Where it shows:** in the avatar window, in OBS or in both. With a background in OBS, the output is no longer transparent.
  - **Settings:** fill the screen, zoom, move, blur, darken or mirror it. Each background remembers its own.
  - **All around, 360°:** the photo or video surrounds the character and turns with the camera. In 3D scenes the floor is placed under the feet automatically; from here you turn, move or resize them.
  - **Window color:** what you see when there is no background. Green and blue help when capturing the window in OBS.
  - **A video does not open?** MP4 (H.264) works on every PC. Some WebM files (VP8 and VP9) need a free add-on from Microsoft: the tab shows a button to get it.
- **Effects:** the outline and 23 camera effects. They show in the avatar window and in OBS, with the 3D model and with the 2D image.
  - **Tap one to turn it on** and again to turn it off. You can combine several, and each has its own strength slider. **Remove all** turns them all off at once.
  - **Outline** puts an edge around your character so it stands out. Choose its color or **Rainbow**, its **Thickness** and its **Glow**.
  - **Fisheye** has three shapes: round with black around it, round with just the ring, or the whole window. In OBS, the black covers whatever is behind; with **Round, ring only** it stays visible.
  - The others: **Handheld camera**, **Dark edges**, **Split colors**, **Dreamy**, **Underwater**, **VHS tape**, **Glitch**, **Pixels**, **Comic**, **Black and white**, **Old film**, **Rainbow**, **Neon**, **Pencil sketch**, **Thermal camera**, **Hologram**, **Rain on glass**, **Heartbeat**, **Swirl**, **Mirror**, **Kaleidoscope** and **Upside down**.
  - You can also use them as Twitch redeems, so they only last a while.
- **Position** (2D and PNGTuber): size and place of the drawing in the window and in OBS.
- **Poses & Framing** (3D only): 5 preset poses, the camera framing and the hands seen from above.
- **Window:** always-on-top toggle, borderless, transparent background, click-through, and quick sizes.

---

## 7. Facial Expressions & Global Hotkeys

In **Expressions**, choose **Always** (toggle) or **Temporary** (auto-reset after N seconds) and bind global hotkeys that work in the background even while gaming.

- **Tongue out** has its own button and key. Under **Tongue** you choose how it moves (*Still*, *Side to side*, *Up and down*, *Yummy*, *Puppy panting* or *Waves*) and how far it comes out (`50 – 300%`). It works with VRoid Studio models. If your model has its own tongue gesture, it only goes in and out.

---

## 8. Clean OBS Output (Works Even When Avatar Window Is Hidden or Minimized!)

Stream **only the avatar** (3D, 2D or PNGTuber) with zero buttons or UI:
1. Open **OBS** in the menu. The three addresses are there: the character, the redeem screen and the hands. Choose **True transparent background (Alpha PNG)** or **MJPEG** (with optional `#00FF00` Chroma Key).
   - With a background set in **Appearance → Background**, OBS receives the character with it. Turn off **In OBS** there to get the transparency back.
2. Click **Start clean OBS output** and copy the URL (`http://127.0.0.1:18765/obs`).
3. Add a **Browser Source** in **OBS Studio** and paste the URL.
4. **Hide or minimize the avatar window freely:** PIM Tracker automatically switches to offscreen GPU rendering so your OBS feed **never pauses**.
5. *(Optional)* **Hands in another source:** under **Hands seen from above** choose **Separate, in OBS**, copy its address (`http://127.0.0.1:18765/hands`) and add another **Browser Source** of 800 × 600. The character keeps coming through its own address, now without the box. Turn off **With background and frame** if you want just the hands and the keyboard or controller, with nothing behind them. To zoom in, open **Camera** in the avatar bar: a box appears that only you can see. They do not show during dances or in 2D mode.
6. *(Optional)* **Images, videos and sounds from your redeems:** in **OBS → Redeem screen**, copy the address (`http://127.0.0.1:18765/screen`) and add another **Browser Source** with the size of your scene (for example, 1920 × 1080), on top of everything. To hear the sounds through OBS, tick **Control audio via OBS**.
7. **Did you capture the avatar window by its title?** It is called “PIM Tracker” since 0.2.7: pick it again once in OBS.
8. *(Optional)* Use OBS's **Start Virtual Camera** to bring your avatar into Discord, Zoom, or Meet.

---

## 9. Twitch Integration (1-Click OAuth, Channel Points + Chat)

Viewers can trigger dances, expressions, effects and poses, or transform your character live. The **Twitch** section has four tabs: **Rules**, **Rewards**, **Events** and **Launcher**.

### Rules: what each reward or command does

1. Open **Twitch → Rules** and click **Sign in with Twitch** (1-click OAuth — no manual Client ID setup needed).
2. EventSub (Channel Point redemptions) and Chat connect automatically and load your active rewards.
3. Click **`+ Add Twitch rule`** to launch the step-by-step wizard:
   - **1. How is it triggered?** By a **Channel Point Reward** (pick it from the list), a **Chat Command** (e.g. `!macarena`) or a **Button or key**, without Twitch. Any of them can also have its own key.
     - **Who can use it?** For commands: anyone, or only subscribers, VIPs or moderators (several at once if you like), or only you. You always can. Followers cannot be chosen, because Twitch chat does not say who follows you.
   - **2. What should the avatar do?** Tap a tile:
     - **Dance** or **.vrma animation:** you also choose where the camera goes meanwhile.
     - **Facial expression**, **Change pose**, **Switch to PNGTuber / state** and **Stop dance**.
     - **Change color or texture:** tap a whole part (hair, clothes, eyes…) or a single texture, which lights up on the avatar when you point at it. Then choose the color, how much it tints and the glow. **The whole avatar** and the whole parts also work in 2D: with separate images the entire drawing changes, and with a `.pmnk` model it can also be done by parts.
     - **Go bald:** removes all the hair. If a hat or a pair of ears goes with it, tap them to keep them.
     - **Stick out the tongue:** choose how it moves and how far it comes out. Works with VRoid Studio models and with models that include their own tongue gesture.
     - **Camera effect:** any of them, or several at once, with their strength.
     - **Throw something:** your avatar takes the hit and looks surprised. Works with 3D, 2D and PNG.
       - **22 to choose from:** the messy ones (tomato, egg, cream pie, snowball, water balloon), liquids in any color (water, slime, paint), the ones that bounce (rubber duck, flip-flop, toy hammer, ball, fish, paper ball, bone, coins, hearts, roses, stars), kisses, which stick, and confetti and heart rain.
       - **Your own image:** use yours, ideally a PNG with a transparent background.
       - You set how many, the size, how hard they hit, where they go, the volume and how long stains last.
       - In OBS it shows inside your avatar’s source. The hit plays on your PC and also through the “Redeem screen”, if you have it in OBS.
     - **Clothes and water:** **Rain**, **Dry the clothes** or **Mend the clothes**. The bucket is in **Throw something → Water**. They need **Physics** turned on for that model.
     - **Read the message aloud:** a voice reads what the viewer writes, with no internet and no cost, and the character moves its mouth. At first it uses the Windows voices; with **Download natural voices** (about 400 MB, only once) you get 10 voices that sound much more human, 5 women and 5 men, in English, Spanish, Japanese and 28 more languages. Windows reads Chinese, if it has a Chinese voice installed. These voices are made with AI: tell your audience, for example in the title of the reward, and do not use them to impersonate anyone. **Listen** tries them only on your PC. You choose the voice, volume, speed, pitch, maximum length and the words that are not read. In **People whose messages are not read** you write the names of anyone you do not want to hear. Links are not read, and if a message cannot be read (only links or emojis, or a language with no voice), it says “Sorry, I can't read this.” Stuck keys (“aaaaaaa”) and text pasted over and over get a joke in return; if you turn that option off, they are read once or twice. Laughs are read. The reward must ask for a text; with a command, it reads what comes after it.
     - **Show on screen:** an image, a GIF, a video or a sound on top of your OBS scene. You choose a fixed or random spot, the size, how many appear and how they come in. It needs the **Redeem screen** (section 8).
     - **Switch .vrm model:** pick another of your models by its portrait.
   - **3. Which avatar does it work with?** The 3D model, the 2D image, both, or only the ones you pick in **Choose models**. That way the same reward can do one thing with one model and something else with another. If you created the reward from the app, it turns off by itself on Twitch when it does not work, and turns on again when you go back.
   - **4. Duration & cooldown:** how long it lasts and how long before it can run again. Commands can also have a wait for each person, so nobody repeats them nonstop while everyone else can still use them. When it ends, your color, hair, pose or model comes back. With **No limit**, the change stays until you remove it.
   - **Show it on the avatar while I edit** shows each change right away, in OBS too. Turn it off if you are live.
4. Test any rule with **Test**. While a change is on, its card shows the time left and a **Remove** button. Monitor activity in the live Twitch log.

### Events: followers, subs, Bits and raids

Your character can react on its own, without anyone redeeming anything. Go to **Twitch → Events**, leave **Listen to what happens on the channel** on and pick an event. Each one has its own message and its own actions, and you can use both or just one.

**The message**, the same for all your models:

- **Read it aloud**, **Write it in OBS** or both.
- Tap a ready-made phrase, such as “@ana followed you”, or write your own. `{name}` is the name and `{amount}` the amount. With `@{name}`, the at sign shows on screen and the voice does not say it.
- With Bits and subs, the message the person writes can come out too.
- For the written one, drag it to where you want it to appear and choose the size, the seconds, the box, the colors and how it comes in. **Use this look for every event** copies it to the others, and each one keeps its own image. It needs the **Redeem screen** (section 8).
- **Font:** there are a few at hand and, in **All fonts on your PC…**, any font you have installed in Windows.
- **Image, GIF or video:** put it above, below, on one side, behind, or separate in another place. It can also go inside the box. The video repeats while the message is up, and its sound plays through OBS.

**What your avatar does**, with **+ Add action**: a dance, a color, an effect, throwing things… You can add several, and each one works for all your models or only for the ones you choose.

| Event | You can set a minimum of |
|---|---|
| **New follower** | — |
| **Subscription**, new or renewed | Months subscribed |
| **Gifted subs** | How many at once |
| **Bits** | How many |
| **Raid** | How many people arrive |

- **Different actions** run together, so you can combine a dance and a color.
- **Several of the same kind:** the one with the highest minimum reached is used. With a tomato from 1 Bit and a hammer from 1000, someone sending 1500 throws the hammer. If several dances have the same minimum, one is picked at random, and whatever you made for the model you are wearing goes before the general one.
- **Throw something:** more things can fall with more Bits, more people or more gifts.
- **Permission for followers:** if you had already logged in with an earlier version, press **Grant permission on Twitch** once. Everything else comes through chat, with no new permissions and even without logging in.
- Someone who unfollows and follows again does not trigger it twice until you reconnect. Names containing words from your “Words that are not read” list are neither spoken nor written.
- **Test everything** runs it without waiting for the real thing.

### Rewards: create and change them without opening Twitch

**Twitch → Rewards** lists every reward on your channel.

- **`+ New reward`:** give it a name, price, color, description and limits. Once created, you choose what it does.
- **Switch:** turns it on or off on Twitch. When off, your viewers do not see it.
- **Change what it does**, **Edit** and **Delete** are on every reward.
- **Search, filter and sort:** active, off, with no action, the ones that work in 3D or in 2D, by name or by price.
- **Turn off the ones that do not work in the mode you use (3D or 2D)** is on by default. The ones you turn off yourself stay off.
- **The ones with 🔒** were created on the Twitch website, and Twitch does not let other apps change them. With **Edit** or **Delete** you can open them on Twitch or **Move it to PIM Tracker**: you delete the one on Twitch and the app creates an identical one right away, which keeps doing the same thing.
- **Permission:** if you had signed in with an earlier version, click **Allow on Twitch** the first time. It is needed to create and change rewards.
- The picture of a reward can only be set on the Twitch website.

### Launcher: no Twitch or internet

**Twitch → Launcher** starts any rule with a click, whether you are live or not.

- **`+ New button`** creates one just for you, such as a sound or a rain of images.
- Use **✏** to change what it does and give it a key. It works even while you are in a game.
- The address of the **Redeem screen** for OBS is at the bottom.

> Note: Channel Point redemptions require a Twitch Affiliate or Partner account. Chat commands (`!command`), raids, Bits, subs and the **Launcher** work on any channel, even without logging in.
>
> Dances triggered by chat are ignored with 2D and PNGTuber avatars. If the avatar window is hidden, the dance only shows in OBS.

---

## 10. Languages & Custom Translations

Switch live between **Español (`es`)**, **English (`en`)**, **日本語 (`ja`)**, and **简体中文 (`zh`)** from the menu at the top right or in **Settings → Language**, or export a `.json` template to create and import your own translation into `data/languages/`.

---

*PIM Tracker — Created by **pmnk** ([twitch.tv/thepmnk](https://www.twitch.tv/thepmnk))*
