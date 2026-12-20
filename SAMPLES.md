# Validation samples (text version)

Open `index.html` (or the GitHub Pages site) to listen. Here a **bold** word is substituted or inserted, and a ~~struck~~ word is a reference word the model left out. The selection rule is in the README.

## val_real: real recordings, speaker never seen in training

### [amalgam_tattoo_pigmentation_04_03.wav](audio/val_real/amalgam_tattoo_pigmentation_04_03.flac) (6.3 s; q4all better than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | pichli baar ke baad se sab kaisa chal raha hai koi naya lakshan to nahi hua | |
| v5-v2 | pichli baar ke baad se **kab** **kaise** chal raha hai koi naya lakshan to nahi hua | 2 |
| q4all | pichli baar ke baad se **kab** kaisa chal raha hai koi naya lakshan to nahi hua | 1 |
| q4nopw | pichli baar ke baad se **kab** kaisa chal raha hai koi naya lakshan to nahi hua | 1 |
| j60f | pichli baar ke baad se **kab** kaisa chal raha hai koi naya lakshan to nahi hua | 1 |

### [amalgam_tattoo_pigmentation_04_06.wav](audio/val_real/amalgam_tattoo_pigmentation_04_06.flac) (3.8 s; random)

| | transcript | errors |
|---|---|---|
| reference | theek chal raha hai bas shuru mein thoda ajeeb laga | |
| v5-v2 | theek chal raha hai bas shuru mein thoda ajeeb laga | 0 |
| q4all | theek chal raha hai bas shuru mein thoda ajeeb laga | 0 |
| q4nopw | theek chal raha hai bas shuru mein thoda ajeeb laga | 0 |
| j60f | theek chal raha hai bas shuru mein thoda ajeeb laga | 0 |

### [amalgam_tattoo_pigmentation_04_09.wav](audio/val_real/amalgam_tattoo_pigmentation_04_09.flac) (9.2 s; q4all better than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | tab hum zaroor chhoti biopsy karte hain par aapke case mein sab kuch typical amalgam tattoo jaisa hi lag raha hai | |
| v5-v2 | tab hum zaroor chhoti biopsy karte hain par aapke case mein sab kuch ~~typical~~ **dipal** **amlgamato** jaisa hi lag raha hai | 3 |
| q4all | tab hum zaroor chhoti biopsy karte hain par aapke case mein sab kuch typical **amlgam** tattoo jaisa hi lag raha hai | 1 |
| q4nopw | tab hum zaroor chhoti biopsy karte hain par aapke case mein sab kuch ~~typical~~ **dipal** **amlgamato** jaisa hi lag raha hai | 3 |
| j60f | tab hum zaroor chhoti biopsy karte hain par aapke case mein sab kuch ~~typical~~ **dipical** **aligno** jaisa hi lag raha hai | 3 |

### [amalgam_tattoo_pigmentation_04_14.wav](audio/val_real/amalgam_tattoo_pigmentation_04_14.flac) (11.1 s; q4all better than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | jab aapne pehle biopsy ka naam liya tha to main andar se dar gaya tha mere ek rishtedaar ki biopsy hui thi aur uska result accha nahi nikla tha | |
| v5-v2 | jab aapne pehle **wapas** ka naam liya tha to main andar se dar gaya tha mere ek rishtedaar ki **baapsi** hui thi aur uska result accha nahi nikla tha | 2 |
| q4all | jab aapne pehle biopsy ka naam liya tha to main andar se dar gaya tha mere ek rishtedaar ki **baapsi** hui thi aur uska result accha nahi nikla tha | 1 |
| q4nopw | jab aapne pehle **wapasy** ka naam liya tha to main andar se dar gaya tha mere ek rishtedaar ki **baapsi** hui thi aur uska result accha nahi nikla tha | 2 |
| j60f | jab aapne pehle **bapsi** ka naam liya tha to main andar se dar gaya tha mere ek **istedaar** ki **bapsi** hui thi aur uska result accha nahi nikla tha | 3 |

### [bridge_implant_decision_05_07.wav](audio/val_real/bridge_implant_decision_05_07.flac) (12.8 s; q4all worse than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | bridge banane ke liye unhe aur kaatna padega aur weak daant par zyada load padne se wo toot sakte hain | |
| v5-v2 | bridge banane ke liye unhe aur kaatna padega aur **week** daant par zyada load padne se wo toot sakte hain | 1 |
| q4all | bridge banane ke liye unhe aur kaatna padega aur **week** daant par zyada load ~~padne~~ **par** wo toot sakte hain | 3 |
| q4nopw | bridge banane ke liye unhe aur kaatna padega aur **week** daant par zyada load ~~padne~~ **par** wo toot sakte hain | 3 |
| j60f | bridge banane ke liye unhe aur kaatna padega aur **bhi** daant par zyada load **karne** se wo toot sakte hain | 2 |

### [bridge_implant_decision_05_09.wav](audio/val_real/bridge_implant_decision_05_09.flac) (9.2 s; q4all worse than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | haan implant mein aaspaas ke weak daanton ko chhoone ki zarurat nahi padegi wo surakshit rahenge | |
| v5-v2 | haan implant mein **aas** **paas** ke weak daanton ko chhoone ki zarurat nahi padegi wo surakshit rahenge | 2 |
| q4all | haan implant mein **aas** **paas** ke **week** daanton ko **chhune** ki zarurat nahi padegi wo surakshit rahenge | 4 |
| q4nopw | haan implant mein **aas** **paas** ke **week** daanton ko **chone** ki zarurat nahi padegi wo surakshit rahenge | 4 |
| j60f | haan implant mein **aas** **paas** ke **week** daanton ko **chhone** ki zarurat nahi padegi wo surakshit rahenge | 4 |

### [bridge_implant_decision_05_13.wav](audio/val_real/bridge_implant_decision_05_13.flac) (15.1 s; q4all worse than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | shuru mein bridge sasta lagta hai par agar weak daant baad mein toot gaye to unka ilaaj implant se bhi zyada kharcha lega isliye lambi nazar mein implant hi sasta padta hai | |
| v5-v2 | shuru mein bridge sasta lagta hai par agar weak daant baad mein toot gaye to unka ilaaj implant se bhi zyada kharcha lega isliye lambi nazar mein implant hi sasta padta hai | 0 |
| q4all | shuru mein bridge sasta lagta hai par agar weak daant ~~baad~~ mein toot gaye to unka ilaaj implant se bhi zyada kharcha lega isliye lambi nazar mein implant hi sasta padta hai | 1 |
| q4nopw | shuru mein bridge sasta lagta hai par agar weak daant baad mein toot gaye to unka ilaaj implant se bhi zyada kharcha lega isliye lambi nazar mein implant hi sasta padta hai | 0 |
| j60f | shuru mein ~~bridge~~ **brazta** lagta hai par agar ~~weak~~ **week** baad mein toot gaye to unka ilaaj implant se bhi zyada kharcha lega isliye lambi nazar mein implant hi sasta padta hai | 4 |

### [gingival_overgrowth_medication_05_06.wav](audio/val_real/gingival_overgrowth_medication_05_06.flac) (2.6 s; random)

| | transcript | errors |
|---|---|---|
| reference | surgery ke baad dard hoga kya | |
| v5-v2 | surgery ke baad dard hoga kya | 0 |
| q4all | surgery ke baad dard hoga kya | 0 |
| q4nopw | surgery ke baad dard hoga kya | 0 |
| j60f | surgery ke baad dard hoga kya | 0 |

### [interdental_cleaning_aids_02_07.wav](audio/val_real/interdental_cleaning_aids_02_07.flac) (4.7 s; random)

| | transcript | errors |
|---|---|---|
| reference | haan medical store ya online mil jaata hai main brand bata deta hoon | |
| v5-v2 | haan medical store ya online mil jaata hai main brand bata deta hoon | 0 |
| q4all | haan medical store ya online mil jaata hai main brand bata deta hoon | 0 |
| q4nopw | haan medical store ya online mil jaata hai main brand bata deta hoon | 0 |
| j60f | haan medical store ya online mil jaata hai main **branch** bata deta hoon | 1 |

### [interim_flipper_denture_05_02.wav](audio/val_real/interim_flipper_denture_05_02.flac) (7.3 s; random)

| | transcript | errors |
|---|---|---|
| reference | shuru mein thoda dhyan rakhna hoga sakht cheez seedhe us daant se mat chabaiye | |
| v5-v2 | shuru mein thoda dhyan rakhna hoga sakht cheez seedhe us daant se mat chabaiye | 0 |
| q4all | shuru mein thoda dhyan rakhna hoga sakht cheez seedhe us daant se mat chabaiye | 0 |
| q4nopw | shuru mein thoda dhyan rakhna hoga sakht cheez seedhe us daant se mat chabaiye | 0 |
| j60f | shuru mein thoda dhyan rakhna hoga **sach** cheez seedhe us daant se mat chabaiye | 1 |

### [interim_flipper_denture_05_09.wav](audio/val_real/interim_flipper_denture_05_09.flac) (6.7 s; random)

| | transcript | errors |
|---|---|---|
| reference | agar baar baar badalna pada to permanent solution aane tak ka kharcha kaafi badh jayega ye chinta ho rahi hai | |
| v5-v2 | agar baar baar badalna pada to permanent solution aane tak ka kharcha kaafi badh jayega ye chinta ho rahi hai | 0 |
| q4all | agar baar baar badalna **pad** to permanent solution aane tak ka kharcha kaafi badh jayega ye chinta ho rahi hai | 1 |
| q4nopw | agar baar baar badalna **pad** to permanent solution aane tak ka kharcha kaafi badh jayega ye chinta ho rahi hai | 1 |
| j60f | agar baar baar badalna **pad** to permanent solution aane tak ka kharcha kaafi badh jayega ye chinta ho rahi hai | 1 |

### [interim_flipper_denture_05_11.wav](audio/val_real/interim_flipper_denture_05_11.flac) (5.0 s; q4all better than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | chalo accha hua ek hi flipper poore interim samay mein chal jaata hai | |
| v5-v2 | chalo accha hua ek hi **fliver** poore ~~interim~~ ~~samay~~ **interme** chal jaata hai | 4 |
| q4all | chalo accha hua ek hi **fliver** poore **internet** samay mein chal jaata hai | 2 |
| q4nopw | chalo accha hua ek hi **fliver** poore **internet** samay mein chal jaata hai | 2 |
| j60f | chalo accha hua ek hi **fliver** poore ~~interim~~ ~~samay~~ **interme** chal jaata hai | 4 |

### [orthodontic_mini_screw_anchorage_01_02.wav](audio/val_real/orthodontic_mini_screw_anchorage_01_02.flac) (5.0 s; random)

| | transcript | errors |
|---|---|---|
| reference | last visit ke baad se koi naya problem ya badlav hua kya | |
| v5-v2 | last visit ke baad se koi naya problem ya badlav hua kya | 0 |
| q4all | last visit ke baad se koi naya problem ya badlav hua kya | 0 |
| q4nopw | last visit ke baad se koi naya problem ya badlav hua kya | 0 |
| j60f | last visit ke baad se koi naya problem ya badlav hua kya | 0 |

### [orthodontic_mini_screw_anchorage_01_09.wav](audio/val_real/orthodontic_mini_screw_anchorage_01_09.flac) (2.6 s; random)

| | transcript | errors |
|---|---|---|
| reference | lagane mein dard hoga kya | |
| v5-v2 | lagane mein dard **hua** kya | 1 |
| q4all | lagane mein dard hoga kya | 0 |
| q4nopw | lagane mein dard hoga kya | 0 |
| j60f | lagane mein dard **hua** kya | 1 |

### [orthodontic_mini_screw_anchorage_01_14.wav](audio/val_real/orthodontic_mini_screw_anchorage_01_14.flac) (10.5 s; q4all worse than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | braces se akele itna bada movement karne mein bahut zyada time lagega aur doosre daant bhi khisak sakte hain screw se result jaldi aur zyada precise milta hai | |
| v5-v2 | braces se akele itna bada movement karne mein bahut zyada time lagega aur doosre daant bhi khisak sakte hain screw se result jaldi aur zyada **precies** milta hai | 1 |
| q4all | braces se akele itna bada movement karne mein bahut zyada time lagega aur doosre daant bhi ~~khisak~~ **khisaak** hain screw se result jaldi aur zyada **precize** milta hai | 3 |
| q4nopw | braces se akele itna bada movement karne mein bahut zyada time lagega aur doosre daant bhi ~~khisak~~ **khisaak** hain **store** se result jaldi aur zyada **precies** milta hai | 4 |
| j60f | braces se akele itna bada movement karne mein bahut zyada time lagega aur doosre daant bhi ~~khisak~~ **khisaak** hain **stu** se result jaldi aur zyada precise milta hai | 3 |

### [special_needs_dental_care_01_02.wav](audio/val_real/special_needs_dental_care_01_02.flac) (4.4 s; random)

| | transcript | errors |
|---|---|---|
| reference | aapke daily routine mein ispe koi khaas asar padta hai kya | |
| v5-v2 | aapke daily routine mein **us** **pe** koi khaas asar padta hai kya | 2 |
| q4all | aapke daily routine mein **us** **pe** koi khaas asar padta hai kya | 2 |
| q4nopw | aapke daily routine mein **us** **pe** koi khaas asar padta hai kya | 2 |
| j60f | aapke daily routine mein **us** **par** koi khaas asar padta hai kya | 2 |

### [special_needs_dental_care_01_05.wav](audio/val_real/special_needs_dental_care_01_05.flac) (4.4 s; random)

| | transcript | errors |
|---|---|---|
| reference | haan use nayi jagah aur naye logon se thoda darr lagta hai | |
| v5-v2 | haan use nayi jagah aur naye logon se thoda darr lagta hai | 0 |
| q4all | haan use nayi jagah aur naye logon se thoda darr lagta hai | 0 |
| q4nopw | haan use nayi jagah aur naye logon se thoda darr lagta hai | 0 |
| j60f | haan use nayi jagah aur naye logon se thoda darr lagta hai | 0 |

### [tooth_root_resorption_06_13.wav](audio/val_real/tooth_root_resorption_06_13.flac) (5.4 s; random)

| | transcript | errors |
|---|---|---|
| reference | accha hai hum regular check se poora dhyan rakhenge | |
| v5-v2 | accha hai hum regular check se poora dhyan rakhenge | 0 |
| q4all | accha hai hum regular check se poora dhyan rakhenge | 0 |
| q4nopw | accha hai hum regular check se poora dhyan rakhenge | 0 |
| j60f | accha hai hum regular check se poora dhyan rakhenge | 0 |

## val_dental: dental YouTube, held-out videos, mostly English

### [N2zKs8M0Cc4_00005.wav](audio/val_dental/N2zKs8M0Cc4_00005.flac) (19.1 s; q4all worse than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | today we are here to address some of the top queries and concerns we have been receiving on our various social media platforms joining us today we have doctor merlin george who heads the division of removables at denke dental lab we have doctor lina beni who heads the division of implant at denke dental lab | |
| v5-v2 | today we are here to address some of the top **quaries** and concerns we have been **receving** on our various social media platforms joining us today we have doctor **mulin** **joge** who heads the division of removables at ~~denke~~ dental lab we have doctor lina **bny** who heads the division of implant at ~~denke~~ dental ~~lab~~ | 8 |
| q4all | today we are here to address some of the top **quaries** and concerns we have been **receving** on our various social media platforms joining **as** today we have doctor **mulin** **joge** who **hads** the division of removables at ~~denke~~ dental lab we have doctor lina **bny** who **had** **hers** the **divion** of implant at ~~denke~~ dental ~~lab~~ | 13 |
| q4nopw | today we are here to address some of the top **quaries** and concerns we have been **researing** on our various social media platforms joining **as** today we have doctor **mulin** **joge** who **hads** the **divion** of removables at ~~denke~~ dental lab we have doctor lina **bny** who **had** **hers** the **divion** of implant at ~~denke~~ dental ~~lab~~ | 14 |
| j60f | today we are here to **add** some of the top ~~queries~~ ~~and~~ **quaries** **in** have been **receiding** on our various social media ~~platforms~~ **platfining** **as** today we have doctor **malign** **jaw** who **hets** the **divition** of removables at ~~denke~~ dental ~~lab~~ we have doctor lina **bane** who heads the **divition** of implant at ~~denke~~ dental ~~lab~~ | 19 |

### [N2zKs8M0Cc4_00006.wav](audio/val_dental/N2zKs8M0Cc4_00006.flac) (5.5 s; random)

| | transcript | errors |
|---|---|---|
| reference | and we have doctor nitish who's a quality specialist at the division of implant denticaid dental lab | |
| v5-v2 | and we have doctor nitish who's a quality specialist at the division of implant ~~denticaid~~ dental lab | 1 |
| q4all | and we have doctor nitish who's a quality specialist at the division of implant ~~denticaid~~ dental lab | 1 |
| q4nopw | and we have doctor nitish who's a quality specialist at the division of implant ~~denticaid~~ dental lab | 1 |
| j60f | and we have doctor **neitish** who's a quality specialist at the division of implant ~~denticaid~~ ~~dental~~ ~~lab~~ | 4 |

### [N2zKs8M0Cc4_00010.wav](audio/val_dental/N2zKs8M0Cc4_00010.flac) (3.5 s; random)

| | transcript | errors |
|---|---|---|
| reference | saying that nidish my mouth is bleeding while brushing | |
| v5-v2 | saying that **nitish** my mouth is bleeding **will** brushing | 2 |
| q4all | saying that **nitish** my mouth is bleeding **will** brushing | 2 |
| q4nopw | saying that **nitish** my mouth is bleeding **will** brushing | 2 |
| j60f | saying that **neighish** my mouth ~~is~~ **spliding** **we'll** brushing | 4 |

### [N2zKs8M0Cc4_00013.wav](audio/val_dental/N2zKs8M0Cc4_00013.flac) (15.6 s; q4all worse than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | i was quite surprised that professional like her is unaware of bleeding gums what do you say doctor see maybe sometimes in in very rare situation bleeding gums can be a reason for oral cancer but it's very rare okay but | |
| v5-v2 | i was quite **surprise** that professional like her is unaware of bleeding gums what ~~do~~ **we** say doctor see maybe sometimes in in very rare situation bleeding gums can be a reason for oral cancer but it's very rare ~~okay~~ but | 4 |
| q4all | i was quite **surprise** that professional like her is unaware of bleeding gums what ~~do~~ **we** **said** **ok** see maybe sometimes ~~in~~ in very rare situation bleeding gums can be a reason for oral cancer but it's very rare okay but | 6 |
| q4nopw | i was quite **surprise** that professional like her is unaware of bleeding gums what ~~do~~ **we** say doctor see maybe sometimes ~~in~~ in very rare situation bleeding gums can be a **recent** for oral cancer but it's very rare okay but | 5 |
| j60f | i was quite **surprise** that professional like her is **underware** of bleeding gums ~~what~~ **aur** you say doctor see maybe sometimes ~~in~~ in very rare situation bleeding gums can be a **risk** for oral cancer but it's very rare **right** but | 7 |

### [N2zKs8M0Cc4_00020.wav](audio/val_dental/N2zKs8M0Cc4_00020.flac) (14.7 s; random)

| | transcript | errors |
|---|---|---|
| reference | twice a day twice a day but still poor oral hygiene is tornic stage poor oral hygiene yeah if you do not brush properly then it'll definitely lead to bleeding gums but one way by which we can stop bleeding or reduce | |
| v5-v2 | twice a day twice a day but still poor oral hygiene is **a** **common** **factor** oral hygiene yeah if you do not brush properly then **it** **will** definitely lead to bleeding gums but one way by which we can stop bleeding or reduce | 5 |
| q4all | twice a day twice a day but still poor oral hygiene is ~~tornic~~ **common** **factor** oral hygiene yeah if you do not brush properly then **it** **will** definitely lead to bleeding gums but one way by which we can stop bleeding or reduce | 5 |
| q4nopw | twice a day twice a day but still poor oral hygiene is ~~tornic~~ **coming** **factor** oral hygiene yeah if you do not brush properly then **it** **will** definitely lead to bleeding gums but one way by which we can stop bleeding or reduce | 5 |
| j60f | twice a day twice a day but still poor oral hygiene is ~~tornic~~ ~~stage~~ ~~poor~~ **amalga** hygiene yeah if you do not brush properly then **it** **will** definitely lead to bleeding gums but one way by which we can stop bleeding or **duuse** | 7 |

### [N2zKs8M0Cc4_00021.wav](audio/val_dental/N2zKs8M0Cc4_00021.flac) (3.0 s; random)

| | transcript | errors |
|---|---|---|
| reference | bleeding is using the right brush | |
| v5-v2 | bleeding is using the right brush | 0 |
| q4all | bleeding is using the right brush | 0 |
| q4nopw | bleeding is using the right brush | 0 |
| j60f | bleeding is using the right brush | 0 |

### [N2zKs8M0Cc4_00027.wav](audio/val_dental/N2zKs8M0Cc4_00027.flac) (6.6 s; q4all better than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | gentler kind of sob results sob results yeah and i feel like because of the you know many advertisement | |
| v5-v2 | **gentle** kind of ~~sob~~ ~~results~~ ~~sob~~ ~~results~~ ~~yeah~~ **some** i feel like because of the you know many advertisement | 7 |
| q4all | **gentle** kind of ~~sob~~ ~~results~~ **some** results yeah and i feel like because of the you know many advertisement | 4 |
| q4nopw | **gentle** kind of ~~sob~~ ~~results~~ **some** results yeah and i feel like because of the you know many advertisement | 4 |
| j60f | **gentle** kind of ~~sob~~ ~~results~~ ~~sob~~ **sab** **recess** and i feel like because of the you know many advertisement | 6 |

### [N2zKs8M0Cc4_00030.wav](audio/val_dental/N2zKs8M0Cc4_00030.flac) (2.5 s; random)

| | transcript | errors |
|---|---|---|
| reference | but many people are not aware of flossing | |
| v5-v2 | but many people are not aware of flossing | 0 |
| q4all | but many people are not aware of flossing | 0 |
| q4nopw | but many people are not aware of flossing | 0 |
| j60f | but many people are not aware of flossing | 0 |

### [N2zKs8M0Cc4_00035.wav](audio/val_dental/N2zKs8M0Cc4_00035.flac) (9.8 s; q4all better than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | not with a professional flossing technique he just pulls out a twine from his t shirt and starts starts to floss yeah even he's at least he's fine i'm going yeah in that sense yes | |
| v5-v2 | not with a professional flossing technique he just ~~pulls~~ **pols** **of** **twin** from ~~his~~ **my** **station** and starts starts to floss yeah even ~~he's~~ ~~at~~ ~~least~~ ~~he's~~ ~~fine~~ ~~i'm~~ ~~going~~ **he** **is** **handis** **bance** yes | 18 |
| q4all | not with a professional flossing technique he just ~~pulls~~ **pols** **of** **twin** from ~~his~~ **this** **station** and starts starts to floss yeah even ~~he's~~ ~~at~~ **he** **is** **handis** **all** **this** yeah **and** that sense yes | 15 |
| q4nopw | not with a professional flossing technique he just ~~pulls~~ **pols** **to** **twin** from ~~his~~ **this** **station** and starts starts to floss yeah even ~~he's~~ ~~at~~ ~~least~~ ~~he's~~ ~~fine~~ ~~i'm~~ ~~going~~ ~~yeah~~ ~~in~~ that sense yes | 16 |
| j60f | not with a professional flossing technique he just ~~pulls~~ **polsow** **to** **twin** from ~~his~~ ~~t~~ **mision** and starts starts to floss yeah even ~~he's~~ ~~at~~ ~~least~~ ~~he's~~ ~~fine~~ ~~i'm~~ ~~going~~ ~~yeah~~ ~~in~~ **is** **handis** **bance** | 19 |

### [N2zKs8M0Cc4_00040.wav](audio/val_dental/N2zKs8M0Cc4_00040.flac) (2.1 s; random)

| | transcript | errors |
|---|---|---|
| reference | when patients come and ask | |
| v5-v2 | ~~when~~ **whens** come and ask | 2 |
| q4all | ~~when~~ **whens** come and ask | 2 |
| q4nopw | ~~when~~ **whens** come and ask | 2 |
| j60f | when patients come and ask | 0 |

### [N2zKs8M0Cc4_00045.wav](audio/val_dental/N2zKs8M0Cc4_00045.flac) (9.2 s; random)

| | transcript | errors |
|---|---|---|
| reference | other than using chemicals and alcohol sir and one question which keeps popping you know even in clinics or at among family members is should i use should i get a power toothbrush | |
| v5-v2 | other than using chemicals and ~~alcohol~~ **alcohols** and one question which **keep** **scing** you know even in clinics or **a** **mong** family members ~~is~~ should i use should i get a power toothbrush | 7 |
| q4all | other than using chemicals and ~~alcohol~~ **alcohols** and one question which **keep** **scing** you know even in clinics or **a** **mong** family members ~~is~~ should i use should i get a power toothbrush | 7 |
| q4nopw | other than using chemicals and ~~alcohol~~ **alcohols** and one question which **keep** **scing** you know even in clinics or **a** **mong** family members ~~is~~ should i use should i get a power toothbrush | 7 |
| j60f | other than using chemicals and ~~alcohol~~ **alcohols** and one **to** **essenti** keeps **spping** you know even **when** in clinics or at **mong** family members ~~is~~ should i use ~~should~~ i get a power toothbrush | 9 |

### [N2zKs8M0Cc4_00050.wav](audio/val_dental/N2zKs8M0Cc4_00050.flac) (20.0 s; random)

| | transcript | errors |
|---|---|---|
| reference | taste right yeah it's that's all i just wanted to empty the tube and want us to buy another tube as early as possible so yeah and then feel cleaning oral cavity is very important and at the same time cleaning of a prosthesis present in your mouth is equally important because some people believe that if you have a prosthesis | |
| v5-v2 | ~~taste~~ **sake** yeah ~~it's~~ ~~that's~~ ~~all~~ ~~i~~ **sensitive** wanted to **md** the tube and ~~want~~ **wants** to buy another tube ~~as~~ ~~early~~ **sas** possible so yeah and ~~then~~ ~~feel~~ **feeling** oral cavity is very important and at the same time cleaning of a **prostis** present in your mouth is equally important because some people believe that if you have a **prost** | 18 |
| q4all | ~~taste~~ **says** yeah ~~it's~~ ~~that's~~ ~~all~~ ~~i~~ **sensor** **want** to **end** the tube and ~~want~~ **wants** **tobay** **and** **other** tube ~~as~~ **season** as possible so yeah and then feel cleaning oral cavity is very important and at the same time cleaning of a **prostis** present in your mouth is equally important because some people believe that if you have a **prost** | 18 |
| q4nopw | ~~taste~~ **says** yeah ~~it's~~ ~~that's~~ ~~all~~ ~~i~~ **sensitive** wanted to **end** the tube and ~~want~~ ~~us~~ ~~to~~ **wants** **tobacho** tube ~~as~~ **se** as possible so yeah and then feel cleaning oral cavity is very important and at the same time cleaning of a **prostis** present in your mouth is equally important **like** some people believe that if you have a **prost** | 18 |
| j60f | ~~taste~~ **says** **anyway** it's ~~that's~~ ~~all~~ ~~i~~ ~~just~~ **want** to **mid** the tube and ~~want~~ **wants** to **bye** **unother** tube as **were** as possible ~~so~~ ~~yeah~~ and **i** feel cleaning oral cavity is very important and at the same time cleaning of a **prostis** **pressent** in your mouth is equally important **that's** some people believe that if you have a **prost** | 21 |

### [N2zKs8M0Cc4_00055.wav](audio/val_dental/N2zKs8M0Cc4_00055.flac) (20.0 s; q4all better than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | very important and in market many cleaning aids are available like danger cleansing tablets are available brushes specifically designed for danger is available yes no i think most of the clinics give a denture now nowadays they are giving denture cleansing kits and also they have a service like option | |
| v5-v2 | **it's** very important and in market many cleaning **reeps** are available like danger **clencing** tablets are available **brushing** **specially** **designs** **ko** danger is available yes no i think ~~most~~ ~~of~~ ~~the~~ **kyun** **given** a ~~denture~~ **dry** **now's** they are giving **danger** **clenching** kits and also they have ~~a~~ service like option | 18 |
| q4all | **it's** very important and in market many cleaning **eeps** are available like danger **clencing** tablets are available ~~brushes~~ **brushing** **designs** for danger is available yes no i think ~~most~~ ~~of~~ ~~the~~ **you** give a ~~denture~~ **dry** **now's** they are giving **dinger** **clenching** kits and also they have ~~a~~ service like option | 16 |
| q4nopw | **it's** very important and in market many cleaning **eeps** are available like **der** **clenching** tablets are available ~~brushes~~ **brushing** **designs** for danger is available yes no i think ~~most~~ ~~of~~ ~~the~~ **kyun** give a **dry** **yeah** now **is** they are giving **dinger** **clenching** kits and also they have ~~a~~ service like option | 17 |
| j60f | **it's** very important and in market many cleaning **eeps** are available like danger **clencing** **chablets** are available ~~brushes~~ **braces** **designs** for danger is available yes **so** i think ~~most~~ ~~of~~ ~~the~~ ~~clinics~~ ~~give~~ ~~a~~ **kyon** now **this** they are giving **denger** **clencing** kits and also they have ~~a~~ **servies** like option | 20 |

### [N2zKs8M0Cc4_00056.wav](audio/val_dental/N2zKs8M0Cc4_00056.flac) (9.0 s; q4all better than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | there is ultrasonic cleaning methods of dentures which is available in the clinic so patient can utilize uti what do you say about that like when we are at home how can we easily like you know | |
| v5-v2 | there is ultrasonic cleaning methods of **dangerous** which is available in the clinic so patient can ~~utilize~~ ~~uti~~ ~~what~~ **utrize** you ~~say~~ ~~about~~ **true** like when ~~we~~ **you're** at home how can **be** easily ~~like~~ you **can** | 13 |
| q4all | there is ultrasonic cleaning methods of **dangerous** which is available in the clinic so patient can ~~utilize~~ **utrize** what ~~do~~ you ~~say~~ ~~about~~ ~~that~~ like when ~~we~~ **you're** at home how can **be** easily like you know | 10 |
| q4nopw | there is ultrasonic cleaning methods of dentures which is available in the clinic so patient can ~~utilize~~ ~~uti~~ ~~what~~ ~~do~~ ~~you~~ ~~say~~ **utrize** **what's** like when ~~we~~ **you're** at home how can **be** easily ~~like~~ you **can** | 13 |
| j60f | there is **altrasonic** cleaning methods of **dangerous** which is available in the clinic so patient can ~~utilize~~ **utize** **once** **link** you ~~say~~ ~~about~~ ~~that~~ ~~like~~ ~~when~~ ~~we~~ are ~~at~~ home how can ~~we~~ **be** **isi** you **canno** | 17 |

### [N2zKs8M0Cc4_00060.wav](audio/val_dental/N2zKs8M0Cc4_00060.flac) (18.9 s; q4all worse than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | is more porous so it will absorb more stains even in in that matter even zirconia is a very you know wonderful material actually it is actually it is very resistant to staining and all other discoloration it's a very good material in that matter yeah okay and regarding the bristles also they they don't want to | |
| v5-v2 | is more **powerous** so ~~it~~ ~~will~~ ~~absorb~~ ~~more~~ stains even ~~in~~ in that matter even **zurkona** is a very you know wonderful material actually it is actually it is very resistant to **stain** and all other **discoleration** it's a very good material in that matter yeah okay and regarding the bristles also they they don't want to | 9 |
| q4all | is more **powerous** so ~~it~~ ~~will~~ ~~absorb~~ ~~more~~ stains even ~~in~~ in that matter even **zercona** is a very you know **wondaful** material actually it is actually it is very **recessant** to **stain** and all **that** **discoleration** it's a very good material in that matter yeah okay and regarding the bristles also they they don't want to | 12 |
| q4nopw | is more **powerous** so ~~it~~ ~~will~~ ~~absorb~~ ~~more~~ stains even ~~in~~ in that matter even **zurkona** is a very you know wonderful material actually it is actually it is very **recessant** to **stain** and all **that** **discoleration** it's a very good material in that matter yeah okay and regarding the bristles also they they don't want to | 11 |
| j60f | is more ~~porous~~ ~~so~~ ~~it~~ ~~will~~ ~~absorb~~ **powerful** stains even ~~in~~ in that matter even **zercona** is a very you know **wandaful** material actually it is actually it is very **recessistant** to **stain** and all **that** **discoleration** it's a very good material in that matter yeah okay and **regurning** the bristles also they they don't want to | 14 |

### [N2zKs8M0Cc4_00064.wav](audio/val_dental/N2zKs8M0Cc4_00064.flac) (20.0 s; random)

| | transcript | errors |
|---|---|---|
| reference | long mt prosthesis it is but maintenance part is very important related to implants especially we have to prevent peri implantitis so in market there is interdental brushes multi tufted brushes are available to clean the implant surface and also you have to clean the area below the prosthesis | |
| v5-v2 | long **initi** **processes** it is but maintenance part is very important related to implants especially we have to prevent peri implantitis so in market there is interdental ~~brushes~~ **brushs** **multipted** **brushing** are available to clean the implant surface and also you have to clean the area below the **process** | 7 |
| q4all | long **initi** **processes** it is but maintenance part is very important related to implants especially we have to prevent peri implantitis so in market there is interdental ~~brushes~~ **brushs** **multipted** **brushing** are available to clean the implant surface and also you have to clean the area below the **process** | 7 |
| q4nopw | long **initi** **processes** it is but maintenance part is very important related to implants especially we have to prevent peri implantitis so in market there is ~~interdental~~ **inderdental** **brushs** **multipted** **brushing** are available to clean the implant surface and also you have to clean the area below the **process** | 8 |
| j60f | ~~long~~ **tongue** **processes** it is but maintenance part is very important related ~~to~~ implants especially we have to prevent peri implantitis so in **marker** there is interdental ~~brushes~~ ~~multi~~ **brushs** **multiftebrs** are available to clean the implant surface and also you have to clean the **ada** below the **process** | 11 |

### [N2zKs8M0Cc4_00076.wav](audio/val_dental/N2zKs8M0Cc4_00076.flac) (19.2 s; random, q4all worse than v5-v2)

| | transcript | errors |
|---|---|---|
| reference | you know we have so many things in the market for oral hygiene you know aids are available we all should avail it use it so that you know we can keep smiling and have a good oral health it was a wonderful session and we had a very good talk and discussion it was i believe it was very helpful for me and for many viewers who are watching | |
| v5-v2 | you know we have so many things in the market for oral hygiene you know aids are available we all should **availe** it use it so that you know we can keep smiling and have a good oral health **so** it was a wonderful session and we had a very good talk and discussion it was i believe it was very helpful for me and for many viewers **we** are watching | 3 |
| q4all | you know we have so many things in the market for oral hygiene you know aids are available we all should **availe** it use it so that you know we can keep **smileing** and have a good oral health **so** it was a wonderful session and we had a very good talk and discussion it was i believe it was very helpful for me and for many ~~viewers~~ **bus** **were** watching | 6 |
| q4nopw | you know we have so many things in the market for oral hygiene you know aids are available we all should **awal** it use it so that you know we can keep **smileing** and have a good oral health **so** it was a wonderful session and we had a very good talk and discussion it was i believe it was very helpful for me and for many ~~viewers~~ **bus** **were** watching | 6 |
| j60f | you know we have so many things in the market for oral hygiene you know aids are available we ~~all~~ **also** **available** it use it so that you know we can keep **smileing** and have a good oral health **so** it was a wonderful session and we had a very good talk and discussion it was i believe it was very helpful for me and for many ~~viewers~~ **buals** **we're** watching | 8 |
