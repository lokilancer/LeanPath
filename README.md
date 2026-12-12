<div align="center">

<img src="docs/banner.svg" alt="LeanPath: Log it. Move. Lean out." width="860" />

<br/>

# LeanPath

A free, private weight-loss tracker that runs in your browser.<br/>
Log your weight, watch the ring fill toward your goal, and check your squat form with the camera.

<br/>

<p>
  <img alt="Runs in the browser" src="https://img.shields.io/badge/Runs%20in-any%20browser-D9A184?style=flat&logo=googlechrome&logoColor=white&labelColor=181717" />
  <img alt="No account" src="https://img.shields.io/badge/Account-none-8FA377?style=flat&labelColor=181717" />
  <img alt="Data stays on device" src="https://img.shields.io/badge/Data-stays%20on%20device-8FA377?style=flat&labelColor=181717" />
  <a href="https://github.com/lokilancer/LeanPath/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/lokilancer/LeanPath?style=flat&color=D9A184&labelColor=181717&logo=github" /></a>
</p>

<a href="https://lokilancer.github.io/LeanPath/"><b>Open LeanPath</b></a>

</div>

## What it does

<table>
<tr>
<td width="50%" valign="top">

### Progress

- A **progress ring** around your current weight, filling toward your goal
- Start, change and goal at a glance, in **kg or lb**
- A **trend line** and a rough time-to-goal estimate
- A **4-week activity grid** that lights up on the days you log something

</td>
<td width="50%" valign="top">

### Daily habits

- **Meals** and calories against your own daily target
- **Water** as eight glasses that fill up, with a streak
- **Steps** and **sleep** with simple progress bars
- A gentle warning if a calorie target is very low

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Training

- A **weekly workout plan** with minutes and a check-off for each day
- A running total against the 150-minute weekly guideline
- **Animated exercise demos**: squat, push-up, lunge, plank and glute bridge
- Steps and the most common mistake for every move

</td>
<td width="50%" valign="top">

### Form check (camera)

- Counts your **squat** and **push-up** reps live
- Tells you when to go deeper, keep your chest up or level your hips
- Runs **on your device**: nothing is recorded or uploaded
- Works best from the side, about 2 m away

</td>
</tr>
</table>

## Use it

Open **[lokilancer.github.io/LeanPath](https://lokilancer.github.io/LeanPath/)** on your phone or computer. On a phone, use your browser's menu and choose **Add to Home Screen** to keep it like an app.

Want to run it yourself? It is a single file, so there is nothing to install:

```bash
git clone https://github.com/lokilancer/LeanPath.git
cd LeanPath
# open index.html in any browser
```

The camera needs **https** (or `localhost`), which GitHub Pages already provides.

## Privacy

LeanPath has no account and no server. Your weights, meals and habits are saved in your own browser (local storage) and never leave your device. The camera feed is processed on the device and is not stored. The pose model and fonts are downloaded from public CDNs the first time you use them.

## Roadmap

- Part 5: camera form check (done)
- Export and import your data as a file
- More exercises for the form check

## Disclaimer

LeanPath is not medical advice. Talk to a doctor or dietitian before changing your diet or exercise routine.

## Credits

The look is inspired by [GymMane](https://github.com/InlitX/GymMane) by InlitX. No GymMane code or artwork is used. Pose detection uses [MediaPipe Pose](https://github.com/google-ai-edge/mediapipe), and the type is [Nunito](https://fonts.google.com/specimen/Nunito) (SIL Open Font License).
