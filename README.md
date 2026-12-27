# AI-Based Citizen Helpdesk Bot

A retrieval-first chatbot that answers routine government-service questions
(certificates, Aadhaar, licences, passport, welfare schemes, taxes and more)
in English or Hinglish. It compares the question with a list of FAQs using
TF-IDF and cosine similarity, shows the best answer only when it is confident,
and otherwise refuses to guess and points the user to a helpline.

Course: CAP205 - Project Based Learning in Computer Applications, Section D1P2501
Problem statement: SCA2701-089 (AI Bot for Public Queries)
Mentor: Dr. Jasleen Kaur Paintal, Lovely Professional University

## Features
- Chat page with English and Hinglish questions
- Match percentage and official source link on every answer
- Fallback message when the match is below the threshold (default 0.45)
- FAQ browser with search and category filters (31 FAQs, 8 categories)
- "How it works" page showing cleaned words, top-3 scores and the decision
- Light and dark theme

## How to run
Download the repository and open `index.html` in a browser.
No installation is needed.

## How it works
1. Clean the question (lower case, remove symbols and stop words, fix spellings)
2. Give each word a TF-IDF weight: idf = 1 + ln(N / df)
3. Compare with every FAQ wording using cosine similarity
4. Keep the best score per FAQ and rank them
5. If the top score is at least the threshold, show the answer; otherwise show the fallback

## Technology
HTML, CSS and plain JavaScript (frontend prototype).
Planned for next semester: Flask, SQLite, Sentence-BERT.

## Team
| Name | Registration No. | Role |
|---|---|---|
| Abhishek Kumar Baitha | 12513048 | Chat logic |
| Piyush Gautam | 12515252 | UI and layout |
| Vikram Kaushal | 12516121 | Matching engine |
| Kunal Vats | 12522254 | FAQ content |
| Mir Ryyan | 12525464 | "How it works" page, testing and demo |

## Status
- Done: frontend prototype with in-browser TF-IDF matching
- Planned: Flask REST API, SQLite database and query log, Sentence-BERT comparison,
  admin dashboard, 150+ verified FAQs, full test set

## Notes
- FAQ answers are sample summaries and must be checked against the official
  source link given with each answer.
- The confidence threshold (0.45) is a starting value and is not calibrated yet.
