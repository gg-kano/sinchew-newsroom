# Newsroom desk

The same event gets reported in many places, and a newspaper has to be able to check every fact. This tool gathers the reports, lists the facts for an editor to check, and then writes a first draft in the paper's style.

<table>
<tr><td width="120"><b>Made for</b></td><td>Reporters and editors at Sin Chew Daily, a Chinese-language newspaper in Malaysia</td></tr>
<tr><td width="120"><b>My part</b></td><td>I led the project, from training the model to the web app</td></tr>
<tr><td width="120"><b>Now</b></td><td>In user testing</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python, Flask, Vue 3, vLLM, Docker, and a Qwen 27B model</td></tr>
</table>

## How it works

![Reports become one story, the editor picks the facts, the AI writes, names are checked](assets/how-it-works.gif)

## The real tool

130+ news sites and feeds and 110 Facebook pages come in. Reports of the same event become one card.

![The real tool, from news feed to checked draft](assets/newsroom.gif)

The editor ticks the facts to use. The AI writes only after that.

![Fact list](assets/news-facts.png)

Names in the draft are checked against the paper's own list of 6,000+ terms.

![Draft with a name flagged](assets/news-draft.png)

## The model

The writer is a Qwen 27B model, fine-tuned with LoRA on 17,000+ articles. To choose the training method, editors scored 100 drafts without knowing which method wrote them. The LoRA drafts were best on facts.

<sub>The first animation is an illustration. The screens are the real tool with made-up stories. The code belongs to the client.</sub>
