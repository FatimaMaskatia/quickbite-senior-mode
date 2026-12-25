# QuickBite Senior Mode

**An adaptive, bilingual (Urdu/English) food-ordering app for older adults, built and tested with seniors in Karachi**

QuickBite is a food-ordering web app with two interfaces:

- **Standard**: a conventional delivery-app layout.
- **Senior Mode**: a guided, picture-first, voice-enabled interface. It adapts while it is being used when it notices that the user is struggling.

We built the app for our Human-Computer Interaction course project at the Institute of Business Administration (IBA), Karachi. We then evaluated it in a within-subjects usability study with 16 older adults.

**Live app:** [seniorfoodapp.netlify.app](https://seniorfoodapp.netlify.app)


**Paper:** [Guided and Adaptive: Designing and Evaluating a Senior Mode for Food Ordering with Older Adults in Pakistan](paper/QuickBite_Senior_Mode_IEEE.pdf)

---

## Why

Food-delivery apps assume users who read English, see small text and tap accurately. Senior Mode is designed around five conditions common in older adults:

1. weak eyesight
2. stiff or shaky hands
3. forgetfulness
4. limited English literacy
5. low confidence with technology

## Screenshots

| Standard interface | Senior Mode ordering flow |
| --- | --- |
| ![Standard interface](docs/screenshots/standard-interface.png) | ![Senior Mode flow](docs/screenshots/senior-mode-flow.png) |

| Senior Mode assistance (talk mode, adaptive notice, Urdu) | GUIDED design model |
| --- | --- |
| ![Senior Mode assistance](docs/screenshots/senior-mode-assistance.png) | ![GUIDED model](docs/screenshots/guided-model.png) |

## Features

**Senior Mode**

- **Picture-first ordering.** Large food pictures and picture cards for restaurants and dishes. The search box accepts typing or speech.
- **One decision per screen.** Size, extras, quantity, address and payment each get their own screen, and a five-step tracker shows progress.
- **Order by talking.** A dialogue asks one question at a time in Urdu or English. Every question can also be answered by tapping.
- **Read-aloud helper.** Every screen can be read aloud, and a speaker button repeats it.
- **Help button.** A `?` button on every screen offers "I'm confused", "I made a mistake", "Order by talking" and "Call my family".
- **Tremor-tolerant tapping.** Accidental taps right after a screen change, and repeated taps on the same button, are ignored.
- **Adaptive engine.** Repeated missed taps, errors, voice failures or read-aloud requests trigger one plain-language change, such as bigger buttons, simpler screens, voice guide on, earlier reminders, or a suggestion to order by pictures. Each change comes with **OK** and **Change it back** buttons.
- **Review before ordering.** The order is read back, and each item has a **Change** button.
- **Family settings (demo PIN `1234`).** Family can set food rules, a spending limit and favourite meals, and see an activity log. This was built but not evaluated in the study.

**Research tools**

- Tap the page title three times to open a hidden researcher panel.
- From the panel you can start a session (participant code, task A/B, interface) and export two CSV files: a results file (one row per task) and an event log (every interaction).
- All data stays in the browser's local storage. Nothing is sent to a server.

## Key results (15 older adults who completed both tasks)

| Measure | Standard | Senior Mode |
| --- | --- | --- |
| Exactly correct orders | 4 of 15 | 9 of 15 |
| Errors per task (median) | 8 | 1 (p = 0.005) |
| System Usability Scale (mean) | 52.5 | 70.7 (p = 0.003) |
| Trust, 1–7 (mean) | 4.9 | 5.9 (p = 0.003) |
| Time on task (median) | 116 s | 148 s (not significant) |
| Preferred | 2 | 13 |

Voice recognition was unreliable for older voices: 11 of 29 attempts were understood. The paper covers the full method, results, limitations and the proposed **GUIDED** design framework.

## Tech stack

- **App:** single-page web app in plain HTML, CSS and JavaScript, with no framework and no build step.
- **Installable:** progressive web app, with a manifest and a service worker for installing on Android and caching for slow networks.
- **Voice:** Web Speech API for recognition (`ur-PK`, `en-IN`) and the browser's speech synthesis for read-aloud.
- **Matching:** text and voice matching with an Urdu / Roman Urdu / English synonym list and fuzzy matching by edit distance.
- **Fonts:** self-hosted Atkinson Hyperlegible, Noto Nastaliq Urdu and Nunito.

## Run it locally

No install needed. Serve the `app/` folder over HTTP, because the service worker and the microphone need `http://localhost` or HTTPS:

```bash
cd app
python3 -m http.server 8000
# open http://localhost:8000
```

Voice input works best in Chrome on Android or desktop.

## Deploy

- **GitHub Pages:** this repo includes a workflow (`.github/workflows/pages.yml`) that publishes `app/` on every push to `main`. Turn it on under **Settings → Pages → Source: GitHub Actions**.
- **Netlify:** drag the `app/` folder onto Netlify, or set the publish directory to `app`.

## Repository structure

```
app/                 the QuickBite web app (index.html, service worker, manifest, fonts, icons, images)
paper/               research paper (IEEE format PDF) and its LaTeX source
docs/screenshots/    images used in this README
```

## Team

- Maryam Binte Shahid
- Marium Ali Lakhani
- Fatima Faisal

Human-Computer Interaction course project, Institute of Business Administration (IBA), Karachi, 2026.

## Citation

```bibtex
@misc{quickbite2026,
  title  = {Guided and Adaptive: Designing and Evaluating a Senior Mode for Food Ordering with Older Adults in Pakistan},
  author = {Shahid, Maryam Binte and Lakhani, Marium Ali and Faisal, Fatima},
  year   = {2026},
  note   = {HCI course project, Institute of Business Administration (IBA), Karachi}
}
```

## License

Code is released under the [MIT License](LICENSE). The bundled fonts are under the SIL Open Font License. Restaurants, menus and prices in the app are sample data for the study, not real listings.
