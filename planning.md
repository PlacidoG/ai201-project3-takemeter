

1. Community: What community did you choose and why? Why is this community a good fit for a classification task — what makes the discourse varied enough to be interesting?
- I choose to evalulate the electric, hybrid, gasoline car community because its a popular topic for over 10 years. Transportation, espically cars are used 24/7 everyday.  

2. Labels: What are your 2–4 labels? Define each in a complete sentence. Include 2 example posts per label.
- Label 1: Experience
Reddit: "I would go BMW i4 if you aren't getting a model 3. You can find a used one for 30 to 45k. The Toyota Bz is better for sure this year than past years but they are still behind a bit. The i4 is a luxury car you can get within your price range. BMW has been making EVs a lot longer than Toyota and the i4 is just as good as a Tesla

That was the other car I was looking at was a model 3 long range that i just purchased. My range was less than yours"

- Label 1: Experience
- Reddit "My Kona Electric saved more every month from not using gas than my lease was worth. I leased for $226 and was dumping $300/mo into my flatulent car. Factoring in lack of maintenance and increased insurance, it cost mere pennies to won and operate a brand new car, and this was true from day one.

You can get a used one for a heck of a lot cheaper, and it should likewise pay for itself from day one.

It has a much nocer ride than leaf/bolt, way quieter, is extremely ergonomic and I always beat the manufacturer range by at least ten miles. I regularly get 300+ miles on a charge." 

- Label 2: Hot_Take
Reddit: "I have had a BMW i4 for 3.5 years and it is by far the best car I have ever driven. I don’t have enough experience with the others to give you any comparative info, but I absolutely love the i4. It was the top rated car on consumer reports last time I looked, and you’ll find almost universally that current owners love it."

- Label 2: Hot_Take
 Reddit:"Tesla is the gold standard when it comes to EVs. Simple, reliable, excellent charging network, and the FSD is in a lage of it's own."

 - Label 3: Analysis 
 Reddit: "To be more specific, EV carbon cost is not 0 after manufacture because it depends on where you get your electricity from and how long you drive the vehicle before either replacing the battery or, more likely, getting a new car. The people who are going to produce the least carbon by driving are probably going to be people who buy an EV and stick with it for 5 or so years at least in an area that's not mainly coal generated."

 - Label 3: Analysis 
 Reddit: "It all depends on the energy source.

Hybrids will burn gas throughout their life. There isn't much way to get around that. And there is additional environmental impact from frequent oil changes. Then there is the emissions created from oil processing for gas and diesel as well as all the auxiliary fuel used for transporting oil from source to refinery and distribution to gas stations. By some estimates for every gallon of gas that makes it the consumer market, 3 gallons are consumed for processing and transport. Those emissions are usually not factored in and generally cannot be avoided throughout the life of the vehicle.

Pure EVs have other options through to use electricity from non polluting sources. That means after initial manufacture, EVs can potentially operate emission free for the rest of their lives.

How much of a difference there is it is hard to quantify because there are hundreds of variables that factor into how much emissions are produced from any type of vehicle if you actually try to quantify the total emissions from a vehicle through its entire lifecycle."


3. Hard edge cases: What type of post will be genuinely ambiguous between two labels? How will you handle it when you encounter it during annotation?
: If the post contains both evidence and strong language, choose Analysis when the reasoning is doing most of the work; choose Hot_take when the provocation is doing most of the work.

If the post contains both a personal story and a recommendation, choose Experience when the story dominates; choose Analysis when the story is only support for a broader argument.

Very short emotional replies should be excluded from the main dataset unless they still express a clear stance relevant to the EV/hybrid/gas question.

When uncertain, ask: What is this post mainly trying to do? Reason, narrate, or declare.

Keep an ambiguity log during annotation with four fields: text ID, labels considered, final label, and short reason. This improves consistency and gives strong material for the README’s “difficult examples” section.

4. Data collection plan: Where will you collect examples? How many per label? What will you do if a label is underrepresented after 200 examples?

: r/whatcarshouldIbuy for practical buyer advice and detailed personal constraints.

r/electricvehicles and r/electriccars for technical, policy, and ownership debate.

r/energy, r/sustainability, and r/AskEngineers for more analytical and policy-heavy discussion

: 40 raw examples so there is room to remove duplicates, extremely short comments, and borderline off-topic items. A good initial target is:

Label	Target count
Analysis	80
Experience	80
Hot_take	80


5. Evaluation metrics: Which metrics will you use to evaluate your model and why are those the right ones for this specific task? (Accuracy alone is not enough — explain what else you need and why.)
: Accuracy alone is not enough because a model can look good by overpredicting the majority class or by doing well only on easy cases.


6. Definition of success: What performance would make this classifier genuinely useful? What would you accept as "good enough" for deployment in a real community tool?
: Giving a good analysis on the collection of data that answers all questions releated to the topic.
