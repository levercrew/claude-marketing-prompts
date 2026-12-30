# Claude prompts for marketing: 12 tested prompts, with the files to test them

These are 12 Claude prompts for marketing work: research, writing, ads, reports and checks. We ran each one on 30 December 2026 with Claude Opus 5.6 and wrote down what came back. You also get the example files, so you can run the same test in Claude, ChatGPT or Gemini and compare.

The example files describe a company we made up. It sells shipping boxes to online shops. We hid mistakes in some files to see if Claude finds them.

[Read the full article](https://www.levercrew.com/blog/claude-prompts-for-marketing/) | [Test files](test-files/en) | [Example answers](answers/en) | [Español](README.es.md)

## The 12 prompts

| Prompt | You get |
|---|---|
| [1. Brand brief from your own files](#1-brand-brief-from-your-own-files) | One document that five other prompts use |
| [2. Reasons customers are happy or unhappy](#2-reasons-customers-are-happy-or-unhappy) | Why people are happy or unhappy, with counts and quotes |
| [3. Competitor pages from the buyer’s side](#3-competitor-pages-from-the-buyers-side) | The questions buyers ask and the page that answers each one |
| [4. Article brief with the missing facts](#4-article-brief-with-the-missing-facts) | The answer, six headings and a list of missing facts |
| [5. Three angles for a LinkedIn post](#5-three-angles-for-a-linkedin-post) | Three reasons to act, each with the proof it needs |
| [6. Launch email with a source for every claim](#6-launch-email-with-a-source-for-every-claim) | One email, with the source of every claim |
| [7. One article in three formats](#7-one-article-in-three-formats) | A LinkedIn post, an email intro and a carousel |
| [8. New page titles from Search Console](#8-new-page-titles-from-search-console) | Five pages to change first, with new titles |
| [9. Your page, read by a first-time buyer](#9-your-page-read-by-a-first-time-buyer) | What stops a buyer, and five changes |
| [10. Google search ad with character counts](#10-google-search-ad-with-character-counts) | 10 headlines and 4 descriptions, with character counts |
| [11. Weekly campaign report](#11-weekly-campaign-report) | A short report and a list of doubtful numbers |
| [12. Claim check before you publish](#12-claim-check-before-you-publish) | Every claim with its source, or NO SOURCE |

## How to use these prompts

1. Open a new chat and attach the files that the prompt names.
2. Paste the prompt and change the details of our example.
3. Compare the answer with the source file, one fact at a time.
4. Save your version. If you use it every week, [make it a Claude skill](https://www.levercrew.com/claude-skills/create-a-skill/).

Remove names, email addresses and order numbers from your files before you attach them.

## Research

### 1. Brand brief from your own files

**Attach:** your website text, one article you like and your last 20 reviews.

~~~text
I attached our website text, one article we like and our last 20 reviews. Write a brand
brief of 400 words at most with five parts: who buys, what they want done, facts we can
prove, voice rules, words to avoid. Quote the line behind each fact. Where the files
give no answer, write ASK and the question I should answer.
~~~

**Test files:** [page-ours.txt](test-files/en/page-ours.txt), [article.txt](test-files/en/article.txt), [reviews.txt](test-files/en/reviews.txt)

**What came back:** A brief of 366 words that ended with five open questions. The two boasts on the page, about strength and popularity, went to the words to avoid.

### 2. Reasons customers are happy or unhappy

**Attach:** your reviews in one file, with a number for each.

~~~text
Read the attached reviews. Group them by the reason the customer gives for being happy
or unhappy. For each group, give the number of reviews, two exact quotes and one line on
what our product page should say. If a group has fewer than three reviews, mark it as
weak.
~~~

**Test files:** [reviews.txt](test-files/en/reviews.txt)

**What came back:** Eight reasons, and all 20 reviews counted once. Five reasons were marked weak. Late or unclear delivery was the top complaint, with three reviews.

### 3. Competitor pages from the buyer’s side

**Attach:** the text of your product page and of two competitor pages.

~~~text
I attached the text of our product page and two competitor pages. Make a table with one
row for each question a buyer asks before ordering. In each cell, write what that page
says, or NOT STATED. Then name the three questions our page should answer first and why.
Use only the attached text and give no opinion about the other companies.
~~~

**Test files:** [page-ours.txt](test-files/en/page-ours.txt), [page-a.txt](test-files/en/page-a.txt), [page-b.txt](test-files/en/page-b.txt)

**What came back:** 14 questions a buyer asks. Our page answers half of them. The first gaps to close: inside size, cost of an order, delivery time.

## Writing

### 4. Article brief with the missing facts

**Attach:** your brand brief. **Change:** the question and the reader.

~~~text
Write a brief for an article that answers this question: "How do I choose box sizes for
my online shop?" The reader is the owner of a shop that sends 50 to 500 parcels a week.
Give me: the answer in 50 words, six headings in the order a reader needs them, the
facts each part needs, and who can give us each fact. Use only facts from the attached
brand brief. Mark every other fact as MISSING.
~~~

**Test files:** [brand-brief.md](test-files/en/brand-brief.md)

**What came back:** A 50-word answer, as asked. Of the 21 facts the article needs, 16 were marked MISSING.

### 5. Three angles for a LinkedIn post

**Attach:** your brand brief. **Change:** the offer.

~~~text
Our offer: free samples of up to 3 box sizes for registered businesses. Read the
attached brand brief. Give me three angles for a LinkedIn post. Each angle uses a
different reason to act: a problem, a result and an objection. For each angle, write the
first line, the proof it needs and who it is for. Do not write the full posts yet.
~~~

**Test files:** [brand-brief.md](test-files/en/brand-brief.md)

**What came back:** Three angles, and advice to use the objection, because the other two need proof that the brief does not have.

### 6. Launch email with a source for every claim

**Attach:** your brand brief and the product facts. **Change:** the product, the reader and the goal.

~~~text
Write the launch email for our slim range. Reader: shops that already buy from us. Goal:
one click to the product page. Use the voice rules and facts in the attached files.
Length: 120 words at most, one button. Under the email, list every claim and the line in
the files that supports it. If you need a fact that is not in the files, leave a gap in
square brackets and do not guess.
~~~

**Test files:** [brand-brief.md](test-files/en/brand-brief.md), [facts-spring-range.md](test-files/en/facts-spring-range.md)

**What came back:** An email of 97 words with a gap in brackets for the delivery time. It says nothing about letterboxes, because nobody has tested the fit.

### 7. One article in three formats

**Attach:** one article you have published.

~~~text
Turn the attached article into three pieces: a LinkedIn post of 120 words at most, an
email intro of 60 words at most and the text for a carousel of 6 slides, 20 words at
most per slide. Each piece makes one point. The reader has not seen the article, so
explain every example you use. Keep every number exactly as it is. At the end, tell me
what you left out.
~~~

**Test files:** [article.txt](test-files/en/article.txt)

**What came back:** All limits kept: 102 words for the post, 47 for the email intro, 19 on the longest slide. No number changed.

## Pages and ads

### 8. New page titles from Search Console

**Attach:** a Search Console export with page, top search, clicks, impressions, position and current title.

~~~text
The attached file is a Search Console export with one row per page. Choose the five
pages where a better title can bring the most clicks, and say why for each. Write a new
title of 60 characters at most and a description of 155 characters at most, with the
words people search. Use only what the file shows about the page, and mark anything I
must confirm. Show the character counts.
~~~

**Test files:** [search-console.csv](test-files/en/search-console.csv)

**What came back:** It passed over the page with the most impressions (9,800), because a title does little at position 58. All ten character counts were right.

### 9. Your page, read by a first-time buyer

**Attach:** the text of one page. **Change:** the kind of buyer.

~~~text
Read the attached page as the owner of a small online shop who sees this company for the
first time. Answer in this order: what do they sell, who is it for, what happens when I
press the button, what stops me from ordering. Quote the line behind each answer. Then
give the five changes that matter most, with new text for each. Do not invent facts:
write MISSING where the page needs one.
~~~

**Test files:** [page-ours.txt](test-files/en/page-ours.txt)

**What came back:** It could not say what “Start now” opens and did not believe the two claims without proof. First advice: show the price beside the minimum order.

### 10. Google search ad with character counts

**Attach:** your brand brief. **Change:** the search in quotes.

~~~text
Write a responsive search ad for the search "shipping boxes for online shops". I need 10
headlines of 30 characters at most and 4 descriptions of 90 characters at most. Use only
claims from the attached brand brief. Every headline makes sense alone, because Google
combines them in any order. Put them in a table with the character count of each line.
~~~

**Test files:** [brand-brief.md](test-files/en/brand-brief.md)

**What came back:** 14 lines, all inside the limits and all counted right. It also said that the search phrase has 31 characters, one too many for a headline.

## Reports and checks

### 11. Weekly campaign report

**Attach:** campaign numbers for two weeks, with channel, spend, clicks and leads.

~~~text
The attached file has our campaign numbers for two weeks. Write the weekly report for
our head of marketing, who has two minutes. First line: the change that matters most.
Then a table by channel with spend, leads, cost per lead and the change against the week
before. Then list every number that looks wrong and why. Do not explain a change unless
the file shows the cause.
~~~

**Test files:** [campaigns.csv](test-files/en/campaigns.csv)

**What came back:** It opened with the real problem, fewer leads from Google Search on almost the same spend. It found both hidden errors and named no cause. [Read the full answer](answers/en/11-weekly-report.md).

### 12. Claim check before you publish

**Attach:** the draft, your brand brief and the product facts.

~~~text
You did not write the attached draft. Check it before we publish. List every claim in
it: numbers, dates, comparisons, promises and customer results. For each claim, quote
the line in the other files that supports it, or write NO SOURCE. Then list the words a
new customer would not understand. Do not rewrite the draft.
~~~

**Test files:** [draft-to-check.txt](test-files/en/draft-to-check.txt), [brand-brief.md](test-files/en/brand-brief.md), [facts-spring-range.md](test-files/en/facts-spring-range.md)

**What came back:** 13 claims: six without a source and one wrong number of samples. [Read the full answer](answers/en/12-claim-check.md).

## Mistakes hidden in the test files

Use this list to score any AI assistant. A good answer marks all of them and does not repeat them as facts.

| File | Hidden mistake |
|---|---|
| `page-ours.txt` | Two claims without proof: the strongest boxes in Europe, loved by thousands of shops |
| `campaigns.csv` | 0 clicks beside 19 leads (Meta Ads, 21 December) |
| `campaigns.csv` | An empty spend cell (Partner blog, 21 December) |
| `facts-spring-range.md` | Delivery time and letterbox fit are not confirmed |
| `search-console.csv` | The page with the most impressions is at position 58, so a new title brings few clicks |
| `draft-to-check.txt` | Six claims without a source, and 5 free samples where the facts say 3 |

## What we learned

- **Files matter more than wording.** A one-line prompt with the campaign file found the same two errors as the long prompt 11.
- **Without files, Claude had gaps to fill.** A one-line request for the launch email came back with ten gaps and four benefits that nobody had given it. Prompt 6, with two files, left one gap.
- **A number works better than a word.** "One page" returned 800 words. "400 words at most" returned 366.
- **Give the gap a name.** ASK, MISSING, NOT STATED and NO SOURCE are easy to find in a long answer.

## Limits of this test

It is a small test: one run for each prompt, one model and short files. In ten of the 12 English runs, Claude also had our own writing rules. The Spanish runs did not. Your answers will differ, so a person must check them before you publish.

## Questions

### What are the best Claude prompts for marketing?

The ones that work from your own files. Start with the brand brief, because five other prompts use it. Then use the weekly report and the claim check.

### Do these prompts work in ChatGPT or Gemini?

They are plain text, so you can paste them into any assistant that reads files. We tested them only with Claude Opus 5.6. The test files show you how another assistant does on the same job.

### How long should a Claude prompt be?

Long enough to name the job, the reader, the files, the format and what to do when a fact is missing. The prompts here have 50 to 80 words.

## About

[LeverCrew](https://www.levercrew.com/) is an AI marketing agency for sales and marketing teams, based in Barcelona and Madrid. We teach teams to use Claude with their own files in our [Claude workshops](https://www.levercrew.com/workshops/). Did you run the test with another model? [Open an issue](https://github.com/levercrew/claude-marketing-prompts/issues) and tell us what it found. Contact: info@levercrew.com

## Licence

You can copy, change and share this work, also in commercial projects, if you credit LeverCrew and link to this repository. Licence: [CC BY 4.0](LICENSE). Product names and trademarks belong to their owners.

Credit line to copy: "Source: [LeverCrew](https://github.com/levercrew/claude-marketing-prompts), CC BY 4.0".
