# Wisdom and Letting Go of Attachment, Seen Through How Weather Forecasts Are Scored

> Squaring a forecast's miss is a human convention. Working out why it still measures belief led me to what I take to be Buddhism's two aims: seeing the world accurately, and letting go of attachment.

## I could read the boat-race odds right away

The other day I was chatting with a coworker who likes boat racing, and the talk turned to expected value. Expected value is what you can expect to get back, on average, per round when you repeat something many times. As we talked, I could see right away how the odds work.

In Japanese boat racing, all the money bet is pooled, and about 75% of it is split among the winners. The other 25% is taken off first. So the payout on a ticket depends on how much money was bet on it. The more a boat is backed, the lower the payout when it wins.

That means whichever boat you bet on, if you keep betting long enough for things to even out, you get back only about 75% of what you put in. It is built so that you cannot win.

The payouts reflect how everyone else bets. So if there is any value to be found, it is only in finding a boat that is unpopular but has a high chance of winning. More precisely, a ticket whose true chance of winning is well above the popularity shown by its share of the money. To break even on the 75% left after the cut, the true chance has to be about 1.3 times that share.

But I also thought this would be quite hard. Not everyone who bets on boat races is an expert. Still, there is money at stake, so people gather what information they can and pick the boats that look likely to win. So popularity and the chance of winning should not be that far apart.

![On the water of a boat race, a boat rounding the turn mark leaves a white wake](/images/convention-math-honest-cognition-boat.png)

None of this is a big deal in itself. But I think the earlier me would not have thought the mechanism through this far.

Lately I have been studying probability and information theory on my commute, with an AI as the lecturer. I am not used to equations, so it has been harder than anything else I have studied, and it takes a lot of my time. Even without fully understanding it, I feel that in this short time the way I see things has been changing.

The word *surprise* was one example. In probability, the amount of surprise is a number for how low you had estimated, in advance, the chance of what actually happened. If something you thought was fifty-fifty happens, the surprise is small; if something you thought was one in a hundred happens, the surprise is large. As a formula, you take the logarithm of the probability you had assigned to what happened and flip its sign, writing −log *p*. With base 2, −log *p* becomes a scale that goes up by 1 each time the probability halves.

To me, it seemed closer to the gap between a prediction and what happened. Being startled was too narrow a meaning for it.

Why can unfamiliar equations describe human belief so well? This essay is a record of what I studied because that puzzled me. I am still learning, so where I do not understand something, I will say so.

## Squaring a forecast's error is a human convention

There is a way to score how well forecasts do. Say someone forecasts a 70% chance of rain tomorrow. We measure that forecast with a scoring rule called the Brier score.

![Rain clouds spread over the roofs of a town, and in the distance rain is starting to fall](/images/convention-math-honest-cognition-rain-sky.png)

The Brier score squares the difference between the forecast number and the outcome, and averages this over many days of forecasts. The smaller it is, the better the forecasts. Here I will call the value for a single forecast the penalty. The outcome is written as 1 if it rains and 0 if it does not. If you said 70% and it rained, the penalty is (1 − 0.7)² = 0.09. If it did not rain, it is (0 − 0.7)² = 0.49.

Still, why do squares and logarithms show up so much in probability and statistics? Starting with the square, let me try one small calculation.

Take someone who truly thinks there is a 70% chance of rain, and compare whether they say "70%" or flatly say "100%." What we compare is the expected penalty: the expected value of the penalty, as estimated by that person themself. We take the penalty on the 70% of days they think it will rain and the penalty on the 30% of days they think it will not, weight each by its share, and add them.

- Scored with squares: saying "70%" gives 0.7 × 0.09 + 0.3 × 0.49 = 0.21; saying "100%" gives 0.3 × 1 = 0.3
- Scored with the size of the difference as is (absolute value): saying "70%" gives 0.7 × 0.3 + 0.3 × 0.7 = 0.42; saying "100%" gives 0.3

With squares, the "70%" that matches what they think has the smaller penalty. With absolute value, the flat "100%" has the smaller one. When you are scored by absolute value, whenever you think the chance is above 50%, it always pays to say "100%."

Changing only the shape of the scoring changed which behavior pays. The square was one of the shapes that makes saying what you think pay.

![For someone who truly thinks it will rain with 70% chance, the expected penalty under square scoring is smaller for saying "70%" (0.21 vs 0.3), and under absolute-value scoring smaller for flatly saying "100%" (0.42 vs 0.3)](/images/convention-math-honest-cognition-scoring-shape-en.png)

Even so, my unease did not go away. Squaring the difference looks like an operation people simply decided on. Surely it is nothing like a law of nature. And in fact it is not. Square scoring is a convention people set up.

## Human choice enters at deciding what should pay

Then why, if it is only a human convention, can it measure how good a prediction is? It becomes clear if you split the story into three stages.

First is the stage of deciding what should pay. The goal "I want a scoring rule under which saying what you think pays" is something people chose. If there is a situation where you want flat statements to pay, you are free to choose a different rule. This part is human choice.

Next is the stage where the shape of the scoring is fixed. Once you impose that goal as a condition, you can no longer choose the shape freely. In the calculation above, absolute value failed the condition and the square met it. Which shapes meet the condition is settled by mathematics.

But more than one shape meets the condition. The logarithmic shape, which scores by the amount of surprise, meets it too. Which of these shapes to use is again a matter of goals and custom.

Last is the stage of checking whether the world fits the assumptions of the mathematics. For example, errors that come from many small influences added together scatter in a bell curve, high in the middle and sloping gently down on both sides. Where that holds, squared error fits well. On the other hand, there are places where errors are usually small but now and then one is larger by orders of magnitude. This is called having heavy tails. There, the square of a single large error swings the average around, so the average of squares never settles. Which case you are in cannot be settled by mathematics; it can only be checked by experience.

Split this way, the place where human choice enters most is the stage of deciding what should pay. In the language of statistics, a scoring rule under which saying what you think pays is called a proper scoring rule.

Of these three stages, my question spread to both the last one, the side of the world, and the first one, the side of belief. I will write about the side of the world first.

![People choose what should pay, mathematics fixes the shapes of scoring that meet that condition, and experience checks whether the world fits those assumptions. Human choice enters most at the first stage](/images/convention-math-honest-cognition-three-stages-en.png)

## Do living things run on this mathematics too?

This scoring is also at the heart of how language models are pretrained. Pretraining is training a model on huge amounts of text to guess the next word. The model assigns a probability to each candidate for the next word. You take the amount of surprise of the probability it had assigned to the word that actually came, add it up over every position in the text, average it, and make it smaller. That is exactly scoring with logarithms.

That brought me to what I really wanted to know. If LLMs, made to resemble people, run on mathematics like this, do living things have a similar mathematical mechanism?

Part of how living things behave and how brains work can be described quite well by this same mathematics. But opinions are split on whether the brain really computes this way inside, or whether it can just be written this way from outside.

There is a theory that extends this amount of surprise into an account of how brains and living things work as a whole. It is the free energy principle. It holds that brains and living things work to keep surprise low. Since surprise cannot be computed directly, it holds that they keep down a quantity called free energy, which is an upper bound on surprise.

Here, one idea came to me. Even if the inner mechanism is not this mathematics, could something like a phase transition happen that makes the behavior of living things converge on it? A phase transition is when the behavior of a whole made of many parts changes abruptly past some point, the way water turns to ice at 0°C.

![On the surface of a pond, the boundary where water turns to ice runs across the middle](/images/convention-math-honest-cognition-ice-edge.png)

There are at least four ways I can think of in which behavior could come close to this mathematics even though the mechanism inside is not this mathematics.

- Coming close through selection. Even if the inner mechanism is makeshift, whatever cannot predict well is weeded out by evolution or learning, and the behavior of what remains comes close to the optimal form
- Coming close through adding up. Even if the parts are erratic, when many of them gather, the whole follows a simple law
- Coming close on average. Repeating the simple rule "adjust your estimate a little, in proportion to the gap between prediction and outcome" turns out, in the long run, to be a procedure that shrinks squared error
- Coming close because it can always be written that way. In the free energy principle's own terms, anything that keeps itself together and goes on existing can be written as if it were keeping surprise low

Which of these applies to living things is not settled.

The closest to my idea is the second. Even if each part wobbles on its own, when many are added together, the wobble of the whole comes close to a bell curve regardless of the parts' fine details. In physics, details washing out so that only the law of the whole remains is called universality. Near a phase transition, too, laws appear that do not depend on the details, though in a different form from the bell curve. There is also a hypothesis that the brain works near the edge of a phase transition, but there is evidence both for and against it.

There are also clues for telling the four apart. Where the mathematics breaks down differs from one way to another. If behavior came close through selection, it breaks down outside the environment it was selected in, that is, in unfamiliar environments. If it came close through adding up, it holds for the whole but breaks down for each part. If it came close on average, it holds in the long run but breaks down over short times. If it breaks down nowhere, it is closer to the fourth, and to that extent it says nothing of substance. If it "can be written that way" whatever happens, then that way of writing predicts nothing. There is a criticism of the free energy principle that presses on exactly this point.

The phase-transition hypothesis is my own idea, and I do not understand it well. But this way of telling them apart can be read as having the same shape as the story of scoring. In both, you try to learn the shape of something you cannot see directly by looking at where things miss: where a forecast misses the weather, or where the mathematics breaks down.

## What is left without an answer

Having thought this far, I remembered a story about physicists: the more they learn physics, the more the world seems to run by its laws, so much so that they turn to faith, wondering who made such a world. I can understand that feeling a little. In 1960 the physicist Eugene Wigner wrote a paper titled "The Unreasonable Effectiveness of Mathematics in the Natural Sciences."

Part of this strangeness can be resolved. One part is the story above of details washing out. When many parts add together, the details wash out and only simple laws remain. The world may look lawful at the scale we live at because we are looking at what is left after the differences in detail have washed out. Another part is selection. People have chosen to solve the problems that mathematics works on. Mathematics does not work well on the details of the weather, or on how each individual creature behaves.

Even so, I cannot fully answer why the laws that remain take a shape that can be written in mathematics people made. Mathematics fixes a shape from goals people chose, so why does that shape fit the world this well? The question of the last stage hits a dead end here.

Interpretations of this remainder split in two. One is that there is mathematical order on the side of the world. The other is that part of the order is brought in by the framework of the knower. On the latter interpretation, the fit between mathematics and the world has a side to it where the knower is carving up the world with their own framework.

Yogācāra, which I have studied, is a school of Buddhism that holds that the world we experience is not something that exists as it is outside the mind, but something made to appear by consciousness, that is, by the workings of the mind. This view is quite close to the latter interpretation, and looks like a position from which this remainder could be reframed.

Quantum mechanics textbooks describe the state of a thing before measurement as a superposition of many outcomes, and say that measuring it settles on one outcome. QBism, which interprets even the probabilities of quantum mechanics as degrees of belief of the one who measures, is the most thoroughgoing form of the latter interpretation. QBism does not interpret the settling on one outcome at measurement as a process in which something physically collapses on the side of the world. It interprets it as the one who measures getting a result and updating their own belief.

At first I thought: isn't it the measuring device, not a person, that measures the quantum system? But measuring devices are made of matter that also obeys quantum mechanics, so where the outcome settles on one is not written into the equations. Even knowing that, I do not feel there is anything in this position I can accept.

I have come to lean toward seeing probability as a degree of belief, but even I cannot go that far. If anything, I am surprised that this position has a fair amount of support.

## "Honest" was pointing at two things

The question on the side of the world stopped there. From here on, the side of belief.

Proper scoring rules are often explained as scoring rules under which an honest forecast pays. I felt a very strong unease with this way of putting it. What is honest here?

Thinking about it, two things were being called by the same word "honest." One is the number you say matching what you think. The other is the number you say matching how often it actually rains. Statistics calls the latter calibration.

These two can miss separately. If you sincerely think it is 90% and say "90%," but it only rains half the time, you are saying what you think, but the rain is not following your number. From here on, I use "honest" only in the first sense.

## What is left is the gap between what you think and the world

Checked against actual outcomes, honesty is not always best. All a proper scoring rule promises is that your expected penalty, estimated by your own belief, is smallest.

Your actual penalty is set by the true probability on the side of the world. Let the true probability of rain be *p*, and your belief be *b*. For someone who says *b* just as they think it, the penalty is (1 − *b*)² if it rains and *b*² if it does not. Weight these by the true probability *p*, add them, and tidy up, and you get the sum of two terms.

*p*(1 − *p*) + (*b* − *p*)²

The first term, *p*(1 − *p*), is the part you cannot remove, whatever number you say; I will call it the irremovable part. Even if *b* matches *p* exactly, on days that rain with 70% chance, not knowing whether it will rain remains. The second term, (*b* − *p*)², is the part where your belief is off from the world. The closer you bring your belief to the world, the smaller this part gets.

The true *p* is invisible to the forecaster. If they could see it, it would already be their belief. All the forecaster has in hand is *b*, and as long as they estimate with that *b*, the smallest expected penalty comes from saying *b* as it is. So shifting the number you say away from your belief on purpose gains you nothing.

In short, square scoring makes it pointless to let what you say drift from what you think. What is left after that is only the gap between what you think and the world. If you want a smaller penalty, the only way is to bring your belief itself closer to the world.

![A gap between the number you say and your own belief does not pay, as long as you estimate with your own belief. What is left is the gap between your belief and the true probability, (b − p)², and the irremovable part, p(1 − p)](/images/convention-math-honest-cognition-two-gaps-en.png)

I took this as an attempt to calculate the cost of being honest and show it in an equation. It is somewhat simplified, but it connects to the free energy principle. Even if you switch to the logarithmic shape that scores by the amount of surprise, the expected penalty still splits into the irremovable part and a part where belief is off. Free energy, too, can be written as the sum of the surprise of what happened and the amount by which your belief is off from the correct estimate that your own model implies in principle. Both have the same skeleton: besides surprise, there is a part that you can reduce by correcting your belief.

From here I thought it follows that one ought to hold a view that fits how the world actually is, as far as possible. But two provisos come with it.

The first is that this "ought" is conditional. If you decide to score yourself on hits and misses, beliefs that fit the world pay. Whether to score yourself on hits and misses is decided outside the equation. It belongs to the stage of deciding what should pay.

The second is that on the free energy side, things do not run in one direction. In the free energy principle, living things try to keep surprise low. And bringing belief into line with the world is not the only route to lower that surprise. There is also the route of acting on the world, so that what happens matches your prediction. If getting cold would make your prediction miss, you put on a coat and keep your body temperature where you predicted it. Forecasting the weather was a situation where the forecaster cannot move the weather. That is why the only route left was to bring belief into line.

## Wisdom, and letting go of attachment

Looking at these two routes, I thought that what Buddhism aims at is two things: wisdom that grasps the world accurately, and the direction of letting go of attachment.

Put into the equation, it looks like this. The side of grasping the world accurately is bringing belief *b* closer to the true *p*, that is, the direction of making (*b* − *p*)² smaller.

The side of letting go of attachment has to do with the other route. Attachment is clinging to how you want the world to be, or how it must be. To protect the prediction you cling to, you try to move the world to match your wishes. That can be interpreted as the overshoot of the route of acting on the world. Letting go of attachment is loosening that pushing on the world, and not clinging to the prediction itself. Attachment also has another direction: clinging to a belief and not correcting it. That one comes up in the next section.

![There are two routes to reducing surprise: bringing belief into line with the world, and acting on the world so it matches the prediction. Mapping the first onto wisdom and the overshoot of the second onto attachment is this essay's interpretation](/images/convention-math-honest-cognition-two-paths-en.png)

But rather than setting these two side by side as separate goals, placing them as two faces of a single way of seeing may be closer to how Buddhism itself frames it. The early Buddhist suttas teach a sequence: from seeing things as they are, to disenchantment, dispassion, and release. Seeing things as they are, you grow disenchanted with what you were holding on to, craving fades, and you are released from attachment. Seeing rightly does the work of letting go. Seeing is itself the letting go.

![A hand with its fingers loosely open, holding nothing](/images/convention-math-honest-cognition-open-hand.png)

There are also places where this departs from the equation's assumptions. In this scoring, the true probability of rain *p* was fixed on the side of the world, and approaching it was what "accurate" meant. The Madhyamaka school of Buddhism teaches emptiness: the view that nothing has a fixed essence of its own, determined by itself alone. From this view, that "*p* fixed on the side of the world" should also be among the things not to cling to. Seen this way, the wisdom of seeing accurately may lie not in arriving at a complete model of the world, but in seeing that the model is only a model.

## Seeing that the model is only a model

Seeing, in the first place, that the model is only a model. I think this is a major turning point that many people go through in Buddhist practice. It goes by various names: the path of seeing, or in Zen, kenshō, "seeing one's nature." From there begins the practice of learning to see cause and effect accurately.

In the traditional account, the path of seeing is the stage of seeing directly the Four Noble Truths, that is, the four truths of suffering, its cause, its cessation, and the path leading there. The path of cultivation (also called the path of meditation) that follows is the stage of practicing what you saw again and again until it becomes part of you, cutting off the remaining afflictions little by little.

The equation earlier wrote your belief as *b* and the world's true probability as *p*, with different letters. In the Buddhist view, we ordinarily mistake these two for each other. We do not see that our belief is only what our own model put out.

The sequence from the path of seeing to the path of cultivation is a form shared by the Abhidharma treatises, which systematize the Buddha's teaching, and by Yogācāra. The two paths can also be read against the equation. The path of seeing is where you stop mistaking *b* for the world. The path of cultivation is the long buildup, after that, of moving *b* little by little toward *p*.

I think these two are two sides of the same coin. That makes sense when you look at the equation, too. If you mistake *b* for the world and cling to it, then even when results come back telling you that you missed, you cannot take them as misses of your own belief. You write it off as the world being wrong, or as chance, and do not move *b*. That is why the practice of seeing accurately does not progress. Conversely, if you see that *b* is a model, a miss becomes a direct clue for correcting *b*.

![While you mistake b for the world, misses come back but you do not move b. On the path of seeing, you see that b is a model; on the path of cultivation, you move b little by little toward p. Then misses become clues for correcting b](/images/convention-math-honest-cognition-seeing-path-en.png)

One question remains here. With weather forecasts, whether it rained by evening sends back word of a hit or a miss. Then in the practice of seeing cause and effect accurately, what comes back, and how fast?

Seeing cause and effect accurately is said to be something a buddha can do. This can be read as a forecaster whose irremovable part is 0. *p*(1 − *p*) is 0 only when *p* is 0 or 1.

The irremovable part changes with what you know. If all you know is "it rains on 70% of days this season," *p* is 70%, and an irremovable part remains. But if you know that day's clouds and wind as well, that day's *p* moves toward 0 or 1. If you could see every cause and effect behind each day, every day would look settled as "rain" or "no rain," so the irremovable part itself would vanish. A human practitioner can reduce it little by little but never reach 0. That, at least, is how this reading goes.

I also think that which causes and effects one puts weight on seeing differs between traditions and between people. This seems to belong to the first stage. A proper scoring rule does not decide what you forecast. Whether you forecast rain or temperature, and how finely you divide the days, people choose outside the scoring. That people put weight on seeing different causes and effects can be interpreted as differences in choosing which events they are trying to reduce their penalty on.

## Probability may be a story about cognition

Probability and statistics may really be a story about cognition. They are a language for writing down what you believe and how much, and how far that belief is off from the world. If so, they also help in understanding the person I am. I think they are not unrelated to people interested in meditation or Buddhism either.

Seeing things in terms of probability has, I think, sharpened my understanding of my own beliefs and of how my cognition works. I am still studying, so there are shaky parts.

There are things I left undecided. Why mathematics, whose shape is fixed from goals people chose, fits the world this well, I still do not know. Which way living things come close to this mathematics also remains just my idea. And that a buddha is said to be able to see cause and effect accurately, I leave here as a question.

## Sources and references

**The Brier score and proper scoring rules**
- Glenn W. Brier, "Verification of Forecasts Expressed in Terms of Probability," *Monthly Weather Review* 78(1), 1–3, 1950
- Tilmann Gneiting and Adrian E. Raftery, "Strictly Proper Scoring Rules, Prediction, and Estimation," *Journal of the American Statistical Association* 102(477), 359–378, 2007. https://doi.org/10.1198/016214506000001437
- University of Virginia Library, "A Brief on Brier Scores." https://library.virginia.edu/data/articles/a-brief-on-brier-scores

**The effectiveness of mathematics, and QBism**
- Eugene P. Wigner, "The Unreasonable Effectiveness of Mathematics in the Natural Sciences," *Communications on Pure and Applied Mathematics* 13(1), 1–14, 1960
- N. David Mermin, "Physics: QBism puts the scientist back into science," *Nature* 507, 421–423, 2014. https://doi.org/10.1038/507421a

**The critical brain hypothesis**
- Jonathan Touboul and Alain Destexhe, "Can power-law scaling and neuronal avalanches arise from stochastic dynamics?," 2010. https://arxiv.org/abs/0910.0805
- A review defending the criticality hypothesis (*Frontiers in Computational Neuroscience*, 2022). https://pmc.ncbi.nlm.nih.gov/articles/PMC9520604

**The order of the Buddhist path**
- Saṃyutta Nikāya 12.23, "Upanisa Sutta" (from knowledge and vision of things as they are, to disenchantment, dispassion, and release). https://www.accesstoinsight.org/tipitaka/sn/sn12/sn12.023.than.html
- Encyclopedia of Buddhism, "Five Paths" (the path of seeing and the path of cultivation). https://encyclopediaofbuddhism.org/wiki/Five_Paths

**The payout rate of Japanese boat racing**
- Ministry of Land, Infrastructure, Transport and Tourism, "Maritime Report 2019" (in Japanese). https://www.mlit.go.jp/hakusyo/kaijireport/kaijireport01/kairepo01_12.pdf

---

**How this was written:** Claude (Claude Code) wrote the prose and drew the figures, and also translated it from the Japanese original into this English version. For the illustrations and the header image, Claude chose scenes from the text and generated them in a photographic style with the image model gpt-image-2. I chose the look (Solargram, a long-exposure photographic technique). The material was the record of my dialogues studying probability and information theory with an AI as the lecturer, and an interview for this essay in which Claude asked me questions. The interview answers were material; Claude put the writing together. I decided which threads to keep and which to leave out (I left out Ruben Laukkonen's argument, to write about it after studying it properly). I read the full Japanese original before publishing, and I am responsible for its content.
