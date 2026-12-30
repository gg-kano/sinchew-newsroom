# Newsroom desk

An AI writing desk for the editors of Sin Chew Daily, a Chinese-language newspaper in Malaysia.

![How it works, step by step](assets/how-it-works.gif)

<br>

![The real tool, from news feed to checked draft](assets/newsroom.gif)
*The real tool. 130+ news sites and feeds and 110 Facebook pages come in. Reports of the same event become one card.*

<br>

![Fact list](assets/news-facts.png)
*The editor ticks the facts to use. The AI writes only after that.*

<br>

![Draft with a name flagged](assets/news-draft.png)
*Names are checked against the paper's own list of 6,000+ terms.*

<br>

The writer is a Qwen 27B model, fine-tuned with LoRA on 17,000+ articles. Editors scored 100 drafts without knowing which method wrote them, and the LoRA drafts were best on facts.

I led the project, from the model to the web app. It is in user testing.

Made with Python, Flask, Vue 3, vLLM and Docker.

<sub>The first animation is an illustration. The screens are the real tool with made-up stories. The code belongs to the client.</sub>
