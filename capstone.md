# Capstone Project 2 - Art: Alternative Media Covers

## Resources Used
* **UI used for generation:** ComfyUI (Desktop Version)
* **Environment:** Local version
* **Hardware used:** Nvidia RTX 3060 Laptop

---

## 1. Audio Album: d4vd - Feel It

**Original:**
![Original Audio](assets/original/d4vd.jpg)

**AI-Generated Alternative:**
![Generated Audio](assets/generated/d4vd_ai.png)

### Workflow Details
1. **Model:** Juggernaut XL ([Link to Civitai](https://civitai.com/models/133005?modelVersionId=357609))
2. **LoRAs/Adapters:** None
3. **Technical generation details:** 
   * Steps: 30
   * CFG scale: 7.0
   * Sampler: dpmpp_2m
   * Scheduler: karras
   * Resolution: 1024x1024
4. **Prompts used:**
   * *Positive:* cinematic audio album cover, dark emotional aesthetic, close-up of a cracked dark marble statue head wearing a blood-stained white cloth blindfold, glowing red embers flying in the air, dark apocalyptic background with subtle fire, cinematic lighting, dramatic shadows, highly detailed, 8k, photorealistic masterpiece
   * *Negative:* text, words, logo, ugly, deformed, blurry, cartoon, illustration, bright, cheerful
5. **Screenshot of the pipeline:**
![Workflow Audio](assets/screenshots/d4vd_wf.png)

---

## 2. Video (Movie Poster): Spider-Man: Into the Spider-Verse

**Original:**
![Original Video](assets/original/spider-man.jpg)

**AI-Generated Alternative:**
![Generated Video](assets/generated/spider-man_ai.png)

### Workflow Details
1. **Model:** Juggernaut XL([Link to Civitai](https://civitai.com/models/133005?modelVersionId=357609))
2. **LoRAs/Adapters:** None
3. **Technical generation details:** 
   * Steps: 30
   * CFG scale: 7.0
   * Sampler: dpmpp_2m
   * Scheduler: karras
   * Resolution: 896x1152
4. **Prompts used:**
   * *Positive:* epic movie poster, macro photography of a massive glowing holographic spider-web woven between two dark futuristic skyscrapers, glitch art effect, chromatic aberration, vibrant cyan and magenta neon lighting, cyberpunk city background, dynamic angle, visually stunning, highly detailed
   * *Negative:* text, watermark, human, person, spiderman costume, ugly, blurry, low resolution, bad composition
5. **Screenshot of the pipeline:**
![Workflow Video](assets/screenshots/spider_wf.png)

---

## 3. Book: Long Live The King (Web Novel)

**Original:**
![Original Book](assets/original/book.jpg)

**AI-Generated Alternative:**
![Generated Book](assets/generated/book_ai.png)

### Workflow Details
1. **Model:** Juggernaut XL([Link to Civitai](https://civitai.com/models/133005?modelVersionId=357609))
2. **LoRAs/Adapters:** None
3. **Technical generation details:** 
   * Steps: 30
   * CFG scale: 7.0
   * Sampler: dpmpp_2m
   * Scheduler: karras
   * Resolution: 896x1152
4. **Prompts used:**
   * *Positive:* epic fantasy book cover, mysterious dark atmosphere, a massive ornate golden throne overgrown with dark thorny vines, resting in a ruined gothic cathedral, glowing blue magical runes carved into the stone floor, rays of moonlight shining through broken stained glass, masterpiece, detailed digital painting, cinematic lighting, dramatic
   * *Negative:* text, words, title, author name, bright, ugly, low quality, sketch, modern, sci-fi
5. **Screenshot of the pipeline:**
![Workflow Book](assets/screenshots/book_wf.png)