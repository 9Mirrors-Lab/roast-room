# Peter Crone: research queue

The expanded corpus meets the `--deep` research thresholds. Earlier checkpoints below record progress at the time of each pass. The [source manifest](../.claude/skills/roast-room/brains/peter-crone/sources.md) is the list of material consulted. This page is a queue, not another source count.

The queue has 35 official full conversations or long uploads, 30 guest episode links, and 37 supplemental channel uploads at least 10 minutes long. These are candidate links, not a claim of that many independent transcripts. A cut from a full conversation is not a second source. Avoid counting reissues or video and audio editions twice. Prioritize recent founder discussions and independent older long interviews before shorter uploads.

## Continue the deep build

1. Start with the official episode pages and host-published transcripts. Where no transcript is published, use available English captions or transcribe lawfully available public podcast audio locally. Do not use paid, private, or access-blocked material without approval.
2. Save raw material to the ignored `build/peter-crone/` folder. Follow [the repo's fetch and verification workflow](../.claude/skills/newroaster/SKILL.md). Keep the existing S-IDs stable when adding sources. S024–S055 are episode descriptions; link any acquired transcript to the matching description rather than counting the same episode as two long-form sources.
3. Verify title, date, speaker, and transcript completeness before counting it. Strip introductions and ads for meaningful word estimates. Check machine transcripts against the original audio before using a quote. At 80+ usable distinct sources and 500k+ words, rerun extraction, revise the brain, and run the quote checker and a Claude Code single-seat consult.
4. Spot-check a pricing debate, a delegation decision with real capacity limits, and an uncertain launch. A useful answer separates evidence from interpretation, proposes a practical next move, and concedes when another seat owns a real-world constraint.

The portrait uses a [public headshot from Crone's site](https://images.squarespace-cdn.com/content/v1/5939ec248419c20ce67b3336/1604452179980-UJ14V3NTTWAYTHQMJDIZ/Peter_Crone_headshot_bw.jpg) as a likeness reference, and the existing Roast Room style reference. Only generated, aligned frames are shipped.

## Local acquisition checkpoint | December 4, 2026

- The original 55 source files are back in the ignored `build/peter-crone/` directory. The existing quote check still passes: 8 verified, none missing.
- The [official Finding Freedom archive](https://freedom.petercrone.com/podcasts/finding-freedom-with-peter-crone) and its [publisher feed](https://app.kajabi.com/podcasts/2147994095/feed) give us a public audio route independent of YouTube captions. The feed matched all 32 existing description records (S024–S055) by episode number. Verify title and guest before promotion. The trailer and the Vasant Lad guest episode are not in this batch.
- 39 guest episode listings resolved to audio candidates by matching the exact Apple Podcasts episode ID to its listed media enclosure. Listings and unreviewed machine transcripts do not count toward `--deep`. Check for syndicated duplicates and reissues before counting.
- The Mac mini started a three-episode Whisper pilot. The first three address over-responsibility, doing it alone, and people-pleasing. If their transcripts pass basic duration and word checks, the queue continues with founder-relevant guest interviews first. Local queue metadata, candidate transcripts with timestamps, and logs are in `build/peter-crone/deep/`.
- Before promoting a transcript: check speaker and coverage, trim ads and introductions, and link it to its existing description ID where applicable. A machine transcript is not a verified quote source until the wording and speaker are checked against the audio.

### First transcript review | December 4, 2026 (evening Central)

The pilot finished and the local batch continued. Six episodes were checked against publisher episode metadata and audio duration, sampled near the beginning, middle, and end of the timestamped transcripts, and trimmed at the opening and closing where identified. The resulting **85,603 words** are in the ignored local corpus as S056–S061 for paraphrase and research, not as verified quotes. This is not a final ad-stripped word count. The original eight quote checks still pass.

- S056–S058 expand S036, S040, and S038 from episode notes into transcript-backed research. Each pair is one episode. These conversations distinguish doing your part from treating the entire outcome, or someone else's reaction, as your responsibility.
- S059, the [Conscious 500 interview](https://podcasts.apple.com/us/podcast/peter-crone-on-how-to-free-your-mind-in-business-conscious/id1809791837?i=1000766789921), brings the lens directly to founders: examine behavior driven by fear, its effects on other people, and whether the organization is being honest.
- S060 (ManTalks) and S061 (School of Greatness) add examples of uncertainty versus an assumed outcome, and of first asking what a habit protects rather than prescribing more willpower.
- The remaining machine transcripts are staged for separate review. Two priority guest files did not ingest from their listed enclosures; use independent publisher-authorized editions or other distinct candidates rather than counting the failures.

### Second transcript review | December 4, 2026 (late evening Central)

- The Mac produced **67 candidate transcripts** (32 official, 35 guest; 908,354 raw words as of 10:25 p.m. CT). That total includes both speakers and untrimmed machine text. It is not the usable corpus count.
- Promoted eight distinct Finding Freedom conversations, S062–S069, after checking the source crosswalk and media duration, sampling beginning/middle/end, and removing opening reels and four confirmed midrolls. Together with S056–S061, the local build now has **14 reviewed additions and 165,324 boundary-trimmed words**; the first six still need the same midroll pass. All additions are paraphrase-only, with no new verbatim voice anchors. The original eight quote checks still pass.
- S062, S067, and S068 clarify three different kinds of burden: trying to earn belonging by being useful, assuming control of an irreversible outcome, and attempting to carry more real work than available capacity allows. For the advisor, distinguish the belief from the constraint. On delegation, identify the work that can actually move, its owner, and what support or review is needed instead of implying the handoff is purely a mindset issue.
- An initial exact-text overlap screen covered the 67 new candidates and 16 earlier interview texts. No pair had more than 1.9% overlap of the shorter text's distinct eight-word sequences. This helps rule out obvious reproductions, not edited compilations or reissues with different transcription. Hold episodes 10 and 14 separately until their Mastermind clips are mapped against the full sessions; do not count them provisionally.
- The remainder still needs source, speaker, timing, and ad review. Reserve distinct long interviews if duplicates or compilations bring the count below 80. Use the original audio to verify wording and speaker before adding any quote.

### Guest interview review | December 5, 2026 (early morning Central)

- Initial audio batch finished: **68 of 71 candidates transcribed** (32 Finding Freedom, 36 guest; 934,293 raw machine words). Three listed enclosures did not yield usable audio. Raw acquisition is complete; the 80-source and 500,000-word checks are still open.
- Added eight guest interviews as S070–S077 after checking episode identity and media duration, sampling opening/middle/closing text, and cutting identified ad reads and host-only intros/outros. The local build now has **22 reviewed additions, with 294,414 words after the trims documented so far**. This includes both speakers and is not the final cleaned total. No new words are approved for verbatim quotation. All original eight quote checks still pass.
- How this changes the advisor: S070 and S072 separate hindsight from responsibility for repair; S071 and S073 separate positive commitments and quality standards from attempts to avoid a mistake or earn acceptance; S076 treats the founder's forecast and their evidence as separate things; S077 asks what a practice actually accomplishes rather than rewarding compliance with it. Useful launch prompt: name the predicted outcome, identify what evidence actually supports it, then choose a reversible way to learn more. Neither fear nor optimism is evidence.
- The overlap screen now covers all 68 candidates and the 16 original interview texts. Hold the two Mastermind compilations out of the distinct count until clips are crosswalked. The batch has enough candidates on paper, but only a narrow margin if interviews are reissues or insufficient to count; do not round up or substitute description pages.

### Finding Freedom review complete | December 5, 2026

- Added 18 more individual Finding Freedom conversations (S078–S095), with publisher ID, duration, and sampled coverage checked. Removed identifiable teaser reels, midrolls, and host-only promos. The tally is now **40 reviewed additions and 521,090 words after known trims**, including interviewer and participant speech. Use for paraphrase only. The 500,000 usable-word and 80 distinct source gates are still open; this is not a claim about Crone-only words.
- The 32 publisher transcripts now consist of 29 accepted for paraphrase and three held for clip matching (episodes 10, 14, and 21, which contain multiple Mastermind clips). The 25 remaining guest candidates still need review. Intake estimates imply up to 81 long-form sources before additional deduplication and quality exclusions, counting the 16 original interviews. The old description pages are not counted again.
- S080, S087, and S089 give useful ways to ground the seat in real business decisions: define the immediate cash constraint separately from the belief that it is all yours to solve; treat commercial results as data rather than a measure of worth; check whether a deadline is operationally real or inherited from an imagined timetable.
- Reserve candidates not in the existing batches: [Commune with Jeff Krasno](https://www.onecommune.com/blog/the-mind-architect-with-peter-crone) (host transcript), [Mark Groves #194](https://markgroves.com/episode/free-your-mind-liberate-your-soul-with-peter-crone/), [Mark Groves #374](https://markgroves.com/episode/from-victim-to-creator-of-your-life-with-mind-architect-peter-crone/) (check whether it is a reissue of #194), [Melissa Ambrosini #371](https://melissaambrosini.com/podcast/break-free-from-limiting-beliefs-unleash-your-potential-peter-crone/), and [The 2 LADS #17](https://podcasts.apple.com/ca/podcast/episode-17-peter-crone-the-mind-architect/id1575736783?i=1000548217110). These are reserve leads, not counted.
- Initial audio acquisition is finished. The background worker was retired after verifying it had completed and was repeating the same three failed downloads; all receipts and audio remain in place. No new credentials, paid material, or access bypasses were used.

## Deep research handoff | December 5, 2026

- **81 distinct long-form sources:** 16 original interview transcripts, 29 individual Finding Freedom conversations, and 36 independent guest episode records. The three compilation episodes, three failed audio pulls, seven teaching/program pages, and all 32 episode descriptions are outside the 81. Episodes with a description and transcript are counted once.
- **775,276 words toward the 500,000-word requirement:** later reviewed transcript passes only, after removing known sponsor segments, teasers, and host intros/outros. This includes both speakers, not only Crone. It omits original transcript text and the six pilot records that only had boundary trims. The full 65 new records contain 860,879 words after the trims logged so far.
- The review compared publisher IDs, media durations, opening/middle/closing samples, and shared sequences across both the original and new transcripts to identify potential reissues. The screen supported the review but did not take the place of it. Sponsor edits were based on identified boundaries, not a claim that the transcripts were fully proofread.
- The existing advisor and its source manifest are refreshed in place. The advisor now differentiates a real capacity issue from the belief that every decision requires founder approval; it treats an uncertain launch as a question of evidence and downside, not a reason to believe harder. No new direct quotes were added. The quote checker still reports 8 verified, 0 wrong IDs, 0 missing. Raw audio and transcript files stay outside Git.

### Live acceptance check

The refreshed seat loaded in a fresh, direct Claude Code single-seat consult using three synthetic decisions. It protected the 25% pricing margin, recognized the delegation plan had no slack, and rejected a full launch that would breach the cash floor. The first run also added a review to an already full workload; the seat now requires review time to fit inside existing capacity, or the plan to remove work before promising it. A fresh retest kept the price above the floor, paid for the delegation review by replacing existing approval work, and set a capped two-week pilot with a concrete commitment as evidence. Both runs tested the registered seat directly, not interactive slash-command routing. The local app also loaded the roster and updated guidance without changing the default board.

## Official long-form and live sessions (priority)

- [She thought she could NEVER find love again after what happened](https://www.youtube.com/watch?v=t1tRR7yuAPs) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-finding-freedom-from-the-life-you-lost-with-amy))
- [The most traumatized man I've talked to](https://www.youtube.com/watch?v=piNkxBbt4tU) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-finding-freedom-from-always-having-to-be-the-strong-one))
- [Watch This if You Never Feel Good Enough](https://www.youtube.com/watch?v=xO5Q4NJ3oMY) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-never-feeling-good-enough))
- [This conversation can help you love yourself](https://www.youtube.com/watch?v=LZ2gHV6FHhg) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-thinking-theres-something-wrong-with-you))
- [One video to finally end your fear of rejection](https://www.youtube.com/watch?v=a6RCkOQ82V0) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-the-fear-of-rejection-with-yotam))
- [If you feel overwhelmed, watch this conversation](https://www.youtube.com/watch?v=WDFb4XgsfyM) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-the-pressure-to-be-a-perfect-mother))
- [This could remove your anxiety forever | Finding Freedom Podcast](https://www.youtube.com/watch?v=5MEWM6bt8Xc) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-the-fear-of-the-future))
- [Watch this if you constantly worry | Finding Freedom Podcast](https://www.youtube.com/watch?v=nuLboTy69kc) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-the-war-within))
- [Give me 60 minutes, I'll help you love yourself](https://www.youtube.com/watch?v=HlpBN9skr_I) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-feeling-worthless))
- [If you don't love yourself, watch this conversation](https://www.youtube.com/watch?v=sTuk1cJCld8) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-feeling-unwanted))
- [Watch this if you’re processing trauma](https://www.youtube.com/watch?v=PWO3w_VrlAk) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-grief-with-tegan-coming-soon))
- [Say Goodbye to Self-Judgment | Finding Freedom Podcast](https://www.youtube.com/watch?v=pV7vemIrj1o) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-thinking-youre-the-problem-inside-the-mastermind))
- [Two People Finding Freedom in 60 Minutes](https://www.youtube.com/watch?v=jg4HE9yTBVg) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-feeling-like-its-all-up-to-you))
- [Peter Crone Said Something to This Man That Made Him Cry for the First Time in Years](https://www.youtube.com/watch?v=y7CsGtuVfOs) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-survival-mode-with-hvard))
- [46 Years of Playing Small Traced Back to One Moment in Childhood. Peter Crone Found It Live.](https://www.youtube.com/watch?v=EtgMYXy2Pdw) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-keeping-the-peace-with-hanane))
- [Every Time You Try to Fix Yourself You Make It Worse.](https://www.youtube.com/watch?v=pzquUxMSFdA) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-the-need-to-heal-with-phillip))
- [This Is Why Your Dreams Don't Come True | Finding Freedom Podcast](https://www.youtube.com/watch?v=_VCXeFkTl3E) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-doing-it-all-alone-with-leonie))
- [When You Think Everything Is Up to You | Finding Freedom Podcast](https://www.youtube.com/watch?v=Ie-dWBxYT5A) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-carrying-it-all-with-vicky))
- [You Are Not Your Past | Finding Freedom Podcast](https://www.youtube.com/watch?v=nJX4u22leV4) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-your-past))
- [this is the heaviest conversation so far | Finding Freedom Podcast](https://www.youtube.com/watch?v=zaoxMI2qxtE) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-loss-with-cori))
- [Just Because Your Parents Got Divorced Doesn't Mean You Will | Finding Freedom Podcast](https://www.youtube.com/watch?v=6Qwh832Jjzw) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-relationship-avoidance-with-mimi))
- [Do This to Improve Your Life | Finding Freedom Podcast](https://www.youtube.com/watch?v=WCO92JDtsVI) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-addiction-and-chronic-illness-with-john))
- [Your Most Important Priority in 2026 | Finding Freedom Podcast](https://www.youtube.com/watch?v=X5I2fgDitGI) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-inside-the-mastermind))
- [The Identity Lie: She Spent 47 Years Believing She Wasn’t Wanted | Finding Freedom Podcast](https://www.youtube.com/watch?v=a9WqwAJa7Yw) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-the-loneliness-of-not-having-a-relationship-with-male))
- [She Feared Death Until She Realized She'd Never Been Alive | Finding Freedom Podcast](https://www.youtube.com/watch?v=UGaRWj3bZYA) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-the-fear-of-death-with-jane))
- [She Felt Broken For 30 Years, Until This Happened | Finding Freedom Podcast](https://www.youtube.com/watch?v=wG44-OHh_P4) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-the-pain-of-a-parents-divorce))
- [This Might Finally Set You Free For Good | Finding Freedom Podcast](https://www.youtube.com/watch?v=JdXJ35xKvmw) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-the-prison-of-his-fathers-story-with-jason))
- [Emotional Burnout: How Good Men Lose Themselves | Finding Freedom Podcast](https://www.youtube.com/watch?v=l2ZCntYHYW0) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-relationship-patterns-with-pasqual))
- [When A 13-Year-Old Girl Feels Pressure, This Happens... | Finding Freedom Podcast](https://www.youtube.com/watch?v=chVAXkBHKnw) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-chronic-migraines-with-rose))
- [If You Have Financial Anxiety... Please Watch This | Finding Freedom Podcast](https://www.youtube.com/watch?v=vBa0F22SxAo) ([official episode page](https://www.petercrone.com/podcast/2025/8/8/ep-3-finding-freedom-from-money-concerns-with-paul-coming-soon))
- [Anxiety and Panic Attacks Explained | Finding Freedom Podcast](https://www.youtube.com/watch?v=uo2_THxemNk) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-panic-attacks-with-julian))
- [Breakthrough Insight That Caused Her Health Struggles | Finding Freedom Podcast](https://www.youtube.com/watch?v=bZlqlUmzn80) ([official episode page](https://www.petercrone.com/podcast/finding-freedom-from-health-struggles-with-nadya))
- [If you value your health, then this conversation is for you](https://www.youtube.com/watch?v=S4ytpaEymII) (58 min)
- [For anyone tired of carrying it all (you're not alone)](https://www.youtube.com/watch?v=6eP26y0VGd4) (38 min)
- [Truth About What You Want](https://www.youtube.com/watch?v=d1KvbsAuKdw) (38 min)

## Guest conversations (priority)

- [Peter Crone: Accessing Freedom… - HEAL with Kelly - Apple Podcasts](https://podcasts.apple.com/us/podcast/peter-crone-accessing-freedom-peace-and-healing/id1562929417?i=1000664016621)
- [E220 - Peter Crone: The Single…–Know Thyself – Apple Podcasts](https://podcasts.apple.com/st/podcast/e220-peter-crone-the-single-thought-keeping-you-stuck/id1633725927?i=1000801009883)
- [++ episode 99: let's chat with… - As Told by Zink - Apple Podcasts](https://podcasts.apple.com/us/podcast/episode-99-lets-chat-with-peter-crone-the-mind-architect/id1648610931?i=1000668862794)
- [Peter Crone: How To Redesign Y… - The Art of Being Well - Apple Podcasts](https://podcasts.apple.com/us/podcast/peter-crone-how-to-redesign-your-mind-ayurvedic-medicine/id1539535133?i=1000550652201)
- [Peter Crone: Is this one thing… - Biohacking Bestie with Aggie Lal - Apple Podcasts](https://podcasts.apple.com/us/podcast/peter-crone-is-this-one-thing-stopping-you-from-losing/id1679649239?i=1000653289984)
- [Peter Crone & Dr. Daniel Amen … - The David Nurse Show - Apple Podcasts](https://podcasts.apple.com/us/podcast/peter-crone-dr-daniel-amen-mastering-mindset-flow/id1226281669?i=1000675178213)
- [Ep. 10: Peter Crone: What Does… - Wholey Schmidt - Apple Podcasts](https://podcasts.apple.com/us/podcast/ep-10-peter-crone-what-does-freedom-really-mean-a/id1735826749?i=1000660269021)
- [Free Your Mind and Overcome Li…–Serena Loves – Apple Podcasts](https://podcasts.apple.com/gb/podcast/free-your-mind-and-overcome-limitations-with-peter-crone/id1454775188?i=1000645192981)
- [Defeat Your Limiting Beliefs -… - Modern Wisdom - Apple Podcasts](https://podcasts.apple.com/us/podcast/defeat-your-limiting-beliefs-peter-crone-327/id1347973549?i=1000523471157)
- [Peter Crone | How To Remove Su… - The Ideal Day Podcast with Adam Parker - Apple Podcasts](https://podcasts.apple.com/us/podcast/peter-crone-how-to-remove-suffering-and-unlock-true-freedom/id1457973622?i=1000662370006)
- [Exploring Human Identity & Pot… - Evolve With Emily - Apple Podcasts](https://podcasts.apple.com/us/podcast/exploring-human-identity-potential-with-peter-crone/id1448788631?i=1000651048216)
- [You never know what the future…–Uncut and Uncensored with Caroline Stanbury – Apple Podcasts](https://podcasts.apple.com/ca/podcast/you-never-know-what-the-future-is-because-youre-not/id1524317541?i=1000503283376)
- [Heal Your Relationships with t…–Heal Thy Self with Dr. G – Apple Podcasts](https://podcasts.apple.com/ca/podcast/heal-your-relationships-with-the-mind-architect/id1455361893?i=1000651436649)
- [How to Achieve Mental Clarity … - Beyond the Mat - Apple Podcasts](https://podcasts.apple.com/us/podcast/how-to-achieve-mental-clarity-and-freedom-with-peter/id1747375211?i=1000673394525)
- [Peter Crone - The Nature Of Hi… - ManTalks Podcast - Apple Podcasts](https://podcasts.apple.com/us/podcast/peter-crone-the-nature-of-high-performance/id1015078747?i=1000546224326)
- [Dissolving Fears to Free Your … - Be Well by Kelly Leveque - Apple Podcasts](https://podcasts.apple.com/us/podcast/dissolving-fears-to-free-your-mind-with-peter-crone/id1493002505?i=1000523389280)
- [Peter Crone on How to Love You…–The Cathy Heller Podcast – Apple Podcasts](https://podcasts.apple.com/gb/podcast/peter-crone-on-how-to-love-your-authentic-self-be-free/id1191831035?i=1000590956646)
- [#458 The Mind Architect (Peter… - The You Project - Apple Podcasts](https://podcasts.apple.com/us/podcast/458-the-mind-architect-peter-crone/id1342430567?i=1000523573215)
- [Reprogram Your Mind with Peter… - Aubrey Marcus Podcast - Apple Podcasts](https://podcasts.apple.com/us/podcast/reprogram-your-mind-with-peter-crone-291/id521945322?i=1000505219173)
- [The 3 Key Steps to Heal with P... - Uncut and Uncensored with Caroline Stanbury - Apple Podcasts](https://podcasts.apple.com/au/podcast/the-3-key-steps-to-heal-with-peter-crone/id1524317541?i=1000557448044)
- [How to Break Free from the Stories That Secretly Run Your Life (Intelligent Change)](https://www.youtube.com/watch?v=ks6hovlJDRE)
- [Peter Crone on How to Free Your Mind in Business (Conscious 500)](https://www.youtube.com/watch?v=iazw4oIyPvw)
- [Free From Your Self with Peter Crone (Aubrey Marcus #267)](https://www.aubreymarcus.com/blogs/aubrey-marcus-podcast/free-from-your-self-with-peter-crone-amp-267)
- [Peter Crone Can Free Your Mind (Aubrey Marcus #240)](https://www.aubreymarcus.com/blogs/aubrey-marcus-podcast/peter-crone-can-free-your-mind-amp-240)
- [Architect Your Mind To See The Truth (Aubrey Marcus #497)](https://www.aubreymarcus.com/blogs/aubrey-marcus-podcast/architect-your-mind-to-see-the-truth-transcend-suffering-peter-crone-497)
- [The Freedom Of Loving Your Imperfection (Aubrey Marcus #412)](https://www.aubreymarcus.com/blogs/aubrey-marcus-podcast/the-freedom-of-loving-your-imperfection-w-peter-crone-vylana-amp-412)
- [Removing Suffering and Discovering Freedom (WiM243)](https://whatismoneypodcast.com/episodes/removing-suffering-and-discovering-freedom-with-peter-crone-wim243)
- [Break Free From Limiting Beliefs and Free Your Mind (WiM480)](https://www.youtube.com/watch?v=0erUvx7Tiwg)
- [Peter Crone on Finding Freedom, Forgiveness, & Who You Truly Are (Body First Healing)](https://bodyfirsthealingpodcast.buzzsprout.com/2522572/episodes/19539366-peter-crone-on-finding-freedom-forgiveness-who-you-truly-are)
- [Why Willpower Never Actually Changes You (Lewis Howes)](https://lewishowes.com/podcast/why-willpower-never-actually-changes-you-peter-crone/)

## Supplemental official uploads (check for excerpts before counting)

- [How to Stop Judging Yourself & Others](https://www.youtube.com/watch?v=bhTtDeFS_Q8) (25 min)
- [The Power of Releasing Trapped Emotion](https://www.youtube.com/watch?v=zBw3yynGM44) (22 min)
- [Give Me 10 Minutes, And I'll Free Your Mind](https://www.youtube.com/watch?v=JWe3gReBpdw) (10 min)
- [Helping her find PEACE on the other side of a blind spot](https://www.youtube.com/watch?v=w57_zWvQch8) (16 min)
- [Hidden Stress: Why Your Body Holds What Your Mind Avoids](https://www.youtube.com/watch?v=R_lfdJbikqk) (10 min)
- [THESE Three Words Will End Your Anxiety](https://www.youtube.com/watch?v=L1pfJFVAM9I) (10 min)
- [You Don’t Have To Perform To Be Loved](https://www.youtube.com/watch?v=cB-Fpcz1pE4) (11 min)
- [This Is Why You Still Feel Stuck (Even After Doing The Work)](https://www.youtube.com/watch?v=2YMyjO03nEY) (11 min)
- [This Is How You Take Your Life Back](https://www.youtube.com/watch?v=6rwuXJkzLnE) (11 min)
- [How I Turn Triggers Into Freedom (Mindset Shift)](https://www.youtube.com/watch?v=6uHPtZs9JK0) (14 min)
- [Watch This To Feel True Confidence](https://www.youtube.com/watch?v=TNXT2Vo3Ukc) (12 min)
- [The Strongest Relationships All Do This](https://www.youtube.com/watch?v=w-e98rMNkJA) (14 min)
- [This Is Why People Trigger You (How To Stop It)](https://www.youtube.com/watch?v=8M4AktE4IeM) (13 min)
- [Why We Always Attract The Wrong Person](https://www.youtube.com/watch?v=WF1_GHq_PiI) (16 min)
- [Do THIS To Embrace Your Shadow Self](https://www.youtube.com/watch?v=ZGmw_W4DozM) (14 min)
- [These 2 Words Are The Key To Freedom](https://www.youtube.com/watch?v=6Q-ws1wt1ek) (22 min)
- [This Is Why Life Feels So Exhausting](https://www.youtube.com/watch?v=odKO1_sVf-U) (16 min)
- [Create The Life You Want (It All Starts With This)](https://www.youtube.com/watch?v=yKuSM1RnQ3Q) (10 min)
- [This Childhood Lie Trapped Her For 41 Years](https://www.youtube.com/watch?v=UpHFpTtB-ko) (11 min)
- [How To Stop People Pleasing (3 Primal Needs)](https://www.youtube.com/watch?v=kk1Le-3lrh0) (14 min)
- [Dissolves Your Problems (Simple Mindset Shift)](https://www.youtube.com/watch?v=_SbQaIus0xY) (12 min)
- [she was scared to lose her son, until I said this](https://www.youtube.com/watch?v=KVntxJxEVdU) (11 min)
- [Do This Truly Heal Your body](https://www.youtube.com/watch?v=JjTrIP5o0H4) (11 min)
- [Here’s The Truth On Growing From Your Pain](https://www.youtube.com/watch?v=Kkotvx8JkqI) (12 min)
- [This Is How You Finally Release Old Habits](https://www.youtube.com/watch?v=5OoBOIW-tqw) (10 min)
- [How To Finally Stop Your Ego From Being Right (Do This)](https://www.youtube.com/watch?v=zI9asz_s3Ys) (15 min)
- [Realizing This Will Give You Freedom](https://www.youtube.com/watch?v=36p207aTLVM) (12 min)
- [How To Heal Your Subconscious Mind](https://www.youtube.com/watch?v=FuKK5nWiL9U) (10 min)
- [How to Drop the Mask You Didn’t Know You Were Wearing](https://www.youtube.com/watch?v=GAcIVploro4) (14 min)
- [These 3 Words Instantly Freed Me From Heartbreak](https://www.youtube.com/watch?v=gxJvsAicXHg) (17 min)
- [The 1 Thing Holding Her Back](https://www.youtube.com/watch?v=yPwnFNDPj4o) (23 min)
- [This Chat Saved Her Marriage](https://www.youtube.com/watch?v=Uwsa8u6KoOM) (26 min)
- [Finding Love in Your 30s](https://www.youtube.com/watch?v=VQiwOpN1H8Q) (15 min)
- [She Went From Sick to Healthy](https://www.youtube.com/watch?v=yMKNWShinGQ) (17 min)
- [A Safe Space Helps You Heal](https://www.youtube.com/watch?v=pzQk6Ge0Dv8) (15 min)
- [What Your Gut Is Telling You](https://www.youtube.com/watch?v=M7qJj8FYdG4) (16 min)
- [What Triggers You Is a Gift](https://www.youtube.com/watch?v=VYqfmwk1cvc) (23 min)
