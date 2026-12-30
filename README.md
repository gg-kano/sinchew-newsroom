# Newsroom desk

## What is it?

When something happens, many news sites and pages report it. A newspaper has to read all of them, check what is true, and then write its own story.

This tool helps with that work. It gathers the reports, lists the facts, and writes a first draft in the paper's style. Editors check the facts and approve the story. It is made for reporters and editors at Sin Chew Daily, a Chinese-language newspaper in Malaysia, and is now in user testing.

## What I built

I led the project, from training the model to the web app. The picture shows the steps in order.

![Nine steps, from collecting the news to a senior editor approving the story](assets/overview.png)

| Part | What I did |
|:--|:--|
| **Finding the story** | Built the part that collects the news, drops what is not news, and groups reports of the same event |
| **Checking the facts** | Built the step where AI lists the facts and an editor picks which ones to use |
| **Writing the draft** | Built the step that turns the kept facts into a draft in the paper's style |
| **Checking the draft** | Built the check that compares names with the paper's own list and marks risky claims |
| **Training the model** | Fine-tuned a 27B model on 17,000+ articles, and chose the method with editors in a blind test |
| **Running it** | Set up the web app and the models on the server, and connected it to the paper's publishing system |

This is the real tool, with made-up stories:

![The real tool, from the news page to a checked draft](assets/newsroom.gif)

## Finding the story

Many reports about the same event become one card, so an editor sees each story once.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built the collector, the filter and the grouping.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python, BGE-M3, OpenAI models</td></tr>
<tr><td width="120"><b>Result</b></td><td><b>130+</b> news sites and feeds, and <b>110</b> Facebook pages<br>Filtering 3,118 reports: 8 min 54 s before, about <b>18 s</b> after</td></tr>
</table>

### How I did it

An AI model reads each title and summary and drops what is not news. BGE-M3 turns the rest into numbers, so reports that mean the same thing sit close together, even in different languages. A second model then checks each group before it becomes a card.

<p><img src="assets/find-stories.gif" width="720" alt="Reports are collected, an advert is dropped, and the rest become two stories"></p>

## Checking the facts

The AI does not write until an editor has chosen the facts.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built the fact list, the interview tools and the choice of angle.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>OpenAI models, speech-to-text, Vue 3</td></tr>
<tr><td width="120"><b>Result</b></td><td>Only the facts an editor kept are given to the writing model</td></tr>
</table>

### How I did it

**1. List the facts.** AI reads every report and lists the facts, each with its source. The editor can untick, correct or add facts.

<p><img src="assets/check-facts.gif" width="720" alt="The editor keeps three facts and leaves one out"></p>

**2. Add interviews.** Reporters can send recordings, photos and documents. Recordings are turned into text, with who said what, and the facts and quotes are listed the same way. The editor then picks the angle, which is the main point of the story. This is the fact list in the real tool:

<p><img src="assets/news-facts.png" width="720" alt="Fact list in the real tool"></p>

## Writing the draft

The model writes in the paper's style, from the facts an editor kept.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built the writing step and the headline choices.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Qwen 27B fine-tuned with LoRA, vLLM</td></tr>
<tr><td width="120"><b>Result</b></td><td>A first draft, a few headlines to choose from, and versions for social media</td></tr>
</table>

### How I did it

The model gets the angle and the kept facts, in the same layout it saw in training. It is told not to add a quote, a number or a source that is not there. The editor can change the text or ask for another version.

<p><img src="assets/write-draft.gif" width="720" alt="The draft is written from the kept facts"></p>

## Checking the draft

A Chinese newspaper has its own way to write each foreign name, and one wrong character can mean another person.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built the name check and the list of things to look at.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python, OpenAI models</td></tr>
<tr><td width="120"><b>Result</b></td><td>Names are compared with the paper's own list of <b>6,000+</b> names and terms</td></tr>
</table>

### How I did it

**1. Check the names.** Names are checked by code, not by the writing model, so the answer is the same every time. The editor chooses whether to change it.

<p><img src="assets/check-names.gif" width="720" alt="A name is spelled differently from the list, and is fixed"></p>

**2. Mark what is risky.** Another check marks dates that do not match and claims that the facts do not support. A senior editor reads the story before it goes on. This is the draft page in the real tool:

<p><img src="assets/news-draft.png" width="720" alt="Draft in the real tool with a name marked"></p>

## Training the model

A general model can write Chinese, but not like this newspaper. This is how the writing model was trained:

![Clean the articles, turn them into facts, test four ways, then shuffle the facts and train again](assets/training.png)

<table>
<tr><td width="120"><b>What I did</b></td><td>Prepared the data, trained the models and set up the blind test.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Qwen 27B, LoRA, DoRA</td></tr>
<tr><td width="120"><b>Result</b></td><td>Trained on <b>17,000+</b> articles<br><b>100</b> drafts scored by editors, who did not know which method wrote them<br>LoRA was best on facts, and took about <b>15 hours</b> to train. DoRA took about 2 days</td></tr>
</table>

### How I did it

Each article is turned into an angle and a list of facts, and the model learns to write the article back from them. At first it simply followed the order of the list. With the facts shuffled, it has to decide what comes first, like a reporter does.

<p><img src="assets/train.gif" width="720" alt="Facts are taken from an article and shuffled, and the model writes the article back"></p>

## Running it

The web app, the collector and the models each run in their own container.

<table>
<tr><td width="120"><b>What I did</b></td><td>Set up the servers and connected the tool to the publishing system.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Flask, Vue 3, vLLM, Docker</td></tr>
<tr><td width="120"><b>Result</b></td><td>The first test story reached the publishing system in about <b>40 seconds</b><br><b>525</b> automated tests</td></tr>
</table>

### How I did it

The writing model and the grouping model run on a GPU server. The other AI steps go through an API. Reporters, editors and senior editors each see only what they need, and only an approved story can be sent on.

<p><img src="assets/how-it-runs.png" width="720" alt="People open the web app, it asks the right model for each job, and the approved story is sent on"></p>

<sub>The animations are illustrations, and the screens are the real tool with made-up stories. The code belongs to the client.</sub>
