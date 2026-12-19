<img src="assets/header.svg" width="100%" alt="Lakshi VS. MS Computer Science at USC, Los Angeles. LLM agents, machine learning, data analysis, AI apps. A pixel character with a laptop walks along a GitHub contribution grid, lighting tiles that spell Hello World.">

### I build data-driven tools to investigate questions that matter.

I'm a computer science master's student at **USC**, interested in using AI and data to investigate real-world problems. I start with a question, build a system to explore it, and test the results before I trust them.

[LinkedIn](https://www.linkedin.com/in/lakshi-vs-4a1386304/) · [lakshivs07@gmail.com](mailto:lakshivs07@gmail.com)

# Major projects

## 1. [ForeverFree](https://github.com/LakshiVS/foreverfree)

### Can we find a replacement for forever chemicals?

<img src="assets/foreverfree.svg" width="100%" alt="Two water drops land on two coatings. The drop on the best fluorine-free coating sits 2.6 degrees behind the drop on the PFAS coating.">

**Goals**
1. Find a water-repellent coating that works without PFAS, the "forever chemicals" that don't break down in nature.
2. Check whether a team of AI agents could run an experiment like this.

**How it was done:** 207 molecular simulations measured how water drops sit on different coatings. Five AI agents proposed, ran and reviewed one live round of 15 of them.

**Results**
1. None of the fluorine-free coatings tested matched the PFAS one. The closest came within about 3°.
2. The agents were reliable at checking results: in testing, they caught all 24 planted faults without rejecting a single good run. They still needed a human to oversee them.

<sub>Python · Claude agents · LAMMPS · three.js · <a href="https://lakshivs.github.io/foreverfree/">Live site</a></sub>

## 2. [Shotclock](https://github.com/KrishnaPatel1985/shotclock)

### Is the city following its own deadline?

<img src="assets/shotclock.svg" width="100%" alt="A calendar fills one day at a time up to the 60-day limit. Day 60 turns red.">

A team project from the **Claude Impact Lab hackathon, November 2026**.

**Problem:** California gives cities 60 days to decide on a backyard-home application, but applications bounce back for corrections, sometimes for things state law doesn't allow, and nobody tracks the deadline.

**What was built:** An AI tool that checks the application before it goes in, checks the city's reply against state law, and counts the 60 days. Every flag quotes its source.

<sub>Python · TypeScript · Claude API · Streamlit · <a href="https://shotclock-adu.vercel.app">Live demo</a></sub>

## 3. [Bechdel Test in Indian Cinema](https://github.com/LakshiVS/bechdel-test-indian-cinema)

### Do Indian films give women room to talk about more than men?

<img src="assets/bechdel.svg" width="100%" alt="Share of films that pass the Bechdel Test by decade: 7% in 1971 to 1980, 9% in 1981 to 1990, 7% in 1991 to 2000, 35% in 2001 to 2010, 41% in 2011 to 2020.">

**Goal:** See how the representation of women in Indian films has changed over the years.

**How it was done:** A web scraping pipeline started from 15,000+ Hindi, Tamil and Telugu titles and collected and cleaned film transcripts. A custom NLP model then read them and scored each film on the Bechdel Test: do two women talk to each other about something other than a man? After cleaning, more than 5,600 films were compared by year, language, audience rating and major social movements.

**Result:** Indian films have become much better at giving women a voice, but the progress hasn't been steady.

- **About five times better:** fewer than 10% of films passed in the decades up to 2000, against about 41% in 2011 to 2020.
- **A peak, then a slip:** the pass rate hit about 78% in 2010, fell to about 23% by 2018, and has partly recovered since.
- **Movements aren't the whole story:** the big rise came before the 2012 Delhi protests and Me Too, not after them.
- **No cost with audiences:** films that pass are rated about the same as films that don't.

<sub>Python · NLP · Web scraping · Pandas · Seaborn</sub>

# Other projects

- **[Bullet Beats](https://github.com/CSCI-526/Team30-Bullet-Beats)** is a 3D bullet hell shooter where the action follows the rhythm of the music, made in Unity with a team at USC.
- **[Mental Health Chatbot](https://github.com/LakshiVS/Mental-Health-Chatbot)** is a chat app that listens by text or voice, detects the emotion in each message, and replies with a supportive response.
- **[COVID-19 X-ray Detection](https://github.com/LakshiVS/covid-xray-detection)** is a web app where you upload a chest X-ray and a deep learning model predicts whether it shows COVID-19, viral pneumonia, lung opacity or a healthy lung.

# What I work with

- **Languages:** Python, Java, C#
- **AI and data:** LLM agents, Claude API, TensorFlow, Keras, scikit-learn, Hugging Face, Pandas
- **Apps and tools:** Flask, Streamlit, Unity, Power BI, Git, pytest
