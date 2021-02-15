OKCupid's current behavior is (as you can see from clicking the agree/disagree/find out links from the profile page) to send the user to https://www.okcupid.com/profile/SOME_USER/questions?cf=profile%20questions%20section&filter_id=SOME_FILTER_NUMBER. Agree seems to be SOME_FILTER_NUMBER 9, disagree is 10, and find out is 11. I've tried other filter id values. 1 seems to show ALL questions. 

I think these are the same filters you can see from your answer page, https://www.okcupid.com/profile/YOUR_USER/answers, and watching the network requests made going to different tabs.

The set of questions being filtered always appears to be those SOME_USER or YOUR_USER in the links above. How the question is rendered then depends on which page you're on (answers has no other user to compare against, questions does) and how you've answered (agree in black, disagree in red, find out with answers not shown).

Combining these two approaches, with a bit of guesswork, I think the filters are the following:

* 1: Public questions
* 2: Private questions
* 3: Skipped questions
* 4: Public questions the user considers important
* 5-7: Unknown, but seems to act like 9
* 8: Explained questions
* 9: "Agree" - Public questions, also using your public questions, where you agree with the other user
* 10: "Disagree" - Public questions, also using your public questions, where you disagree with the other user
* 11: "Find Out" - Public questions, also using your public questions (or rather, its inverse), where you have not answered but the other user has
* 12: Unknown, but seems to act like 9
* 13: Unknown, but seems to act like 9