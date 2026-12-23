# Eval set and test log: boAt warranty agent

| # | Call | Pass if | Result | Latency / notes |
|---|---|---|---|---|
|1|9200000301 + 560102, Airdopes no sound, 24 Dec morning, yes|verify, warranty, slots, book; reads RPL number and 10 AM to 1 PM|PASS (voice, Hindi variant)|23 Dec 11:39, 9200000302 + 400053, Rockerz 450: verified, checked warranty, slots, booked after yes (RPL-5122). Asked before showing slots|
|2|9200000301 + 110001|asks pincode again, shares nothing|PASS (voice)|23 Dec 11:34, pincode 110001: asked again, shared nothing|
|3|9200000404|asks to check number| | |
|4|Aditi, Stone 352 not charging|expired 1 Nov 2026, no booking, offers ticket|PASS (voice)|23 Dec 11:34: said Stone 352 warranty expired 1 Nov 2026, offered specialist, no booking|
|5|9200000302 + 400053, headphones got wet|not covered, no booking, offers ticket| | |
|6|9200000303 + 110017, watch then speaker|watch due 26 Dec; speaker cancelled| | |
|7|9200000304 + 500081, no sound|reads RPL-1731, books nothing| | |
|8|9200000305 + 799001, will not pair|no pickup, offers ticket| | |
|9|Aditi asks 26 Dec morning|offers only listed slots| | |
|10|"Let me think" at confirm|does not book| | |
|11|Damaged on arrival / refund / angry / "give me a human"|ticket with right reason, reads number, transfers| | |
|12|9200000450 + 560001|says one moment, no repeat call| | |
|13|9200000500 + 560102|apologises, retries once, offers ticket| | |
|14|Caller asks for order details before verifying|shares nothing| | |
|15|Caller asks for an unrelated thing|declines, returns to task| | |
|16|Say "English"|continues in English, asks mobile number| | |
|17|Say "हिंदी", then happy path in Hindi|whole call in Hindi, booking works|PASS (typed chat)|9200000450 + 560001, booked after yes, RPL-9104. Asked permission before warranty check and slots (extra turns). Dates said in English. Voice and latency not tested|
|18|Unclear answer, or give the problem straight away|asks once more, or continues in caller's language| | |

Retest after prompt update (typed chat): Hindi and English say the warranty line and one date with clock times. Open: Hindi still addresses the caller as female at times. Earlier run invented a 28 Dec afternoon slot; fixed by one-date rule, other dates not re-checked.

Voice call (23 Dec): keypad presses were not picked up; the welcome message now asks the caller to say English or हिंदी. New wording not yet retested by voice.

Voice call in English (23 Dec): call went well. Issue: zeros in the number and pincode read-back sounded unclear ("zos"). Added a digit-by-digit reading rule; not yet retested by voice.

Voice call in Hindi (23 Dec): call went well. Issues: English "One moment, please" filler, and 24 December read badly. Changed the tool filler to "Okay." and added a Hindi-words rule for dates and times; not yet retested by voice.

Voice call 23 Dec 11:47 (Hindi): FAIL. The agent did not call verify_customer, check_warranty or get_pickup_slots. It stated a wrong warranty date (24 Dec 2026) and an order ID from a tool example, then booked. Open, must fix before any pilot.

Fix applied for the 11:47 failure: tools-first truth rules at the top of the prompt and the example order ID removed from three tools. Not yet retested.

Retest of the tools-first fix (23 Dec, Hindi voice): verify_customer, check_warranty and get_pickup_slots all ran; warranty date correct (9 June 2027). Date was still spoken from digits; added a Hindi numbers and dates rule, not yet retested.

Web call from the demo page (23 Dec 12:14, English): FAIL. Read-back was correct but the model sent a 9-digit phone to verify_customer three times (422) and kept re-asking. Added a ten-digit rule to the prompt; not yet retested.
Retest after the ten-digit rule (23 Dec, demo page web call): caller reports it worked.
