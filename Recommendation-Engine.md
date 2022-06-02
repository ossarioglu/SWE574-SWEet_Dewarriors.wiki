# System Description and Motivation
We have a recommendation engine, in which we benefit from the Wikidata API and Context-Aware recommendations methodology. Through Wikidata, we can obtain the entities related to the user skills and interests. With this methodology, we intend to order any result-set according to the relevance score, which is a score created by our recommendations algorithm. In the next sections, I will explain the system's properties further.

# Details of the Recommendation Engine's Algorithm
Let's start first with how our system integration works with Wikidata for tagging. When we tag the user skills or the user interests of a User Profile, or when we tag an Offer, we save the complete json of these entities into our database. That is, we always know the entity ids of tags that we used to tag a user profile or an offer.

Additionally, we save the 'P31', 'P279', 'P361', 'P366', 'P5008', 'P5125', 'P1343', 'P3095', 'P61', 'P495', 'P1424', 'P1441',  properties of an entity into the database for both the user profiles and offers in the claims columns of their tables. That is, we obtain a relationships pool, containing the Wikidata categories, the Wikidata instances, etc., from the tags on both sides.

On the other hand, we have the SharityRecommender class, in which we order the offers passed as parameter to the recommend method of this class according to the distance, and match the claims of the logged in user with the claims of the each offer. According to the occurring matches, we increase an offer's relevance score. Let's explain the steps and formula below.

1. Query for the offers that have more than one day to apply.
1. Pass these offers as an argument to the **SharityRecommender.recommend(offers, user, limit=None)** method.
1. If the limit argument's value is not passed and it is None, then an ordered result-set containing every offer will return.
1. **SharityRecommender.__order_by_coordinates(offers, user: User)** method orders the offers result-set according to their distance to the logged in User's location.
1. **SharityRecommender.__calculate_relevance_scores(offers_ordered_by_distance_dataset, user: User)** method produces the relevance scores for each Offer, according to their distance to the User's location and matches with the claims of the User's.
1. **SharityRecommender.__order_offers_by_relevance_scores(relevance_score_dataset: dict, offers, limit: int)** method orders the offers according to the relevance scores and returns the amount of the offers specified in the limit parameter.
1. Unit relevance score for tag matches are calculated according to the rate of user's claims and offer's claims. For example, if there is an offer with 200 claims, and a user's 70 of 100 claims are matching with that offer's claims, the relevance score for claims matching would be 35. However, if there is an offer with 20 claims, and user's 20 of 20 claims are matching with that offer's claims, this means the complete match of the claims and the relevance score for claims matching would be 100. This is also means that the user's interests and skills tags are completely same with the offer's tags. The maximum tag relevance score is 100 while the maximum location relevance score is 1.
1. In addition to the specifications above, if an offer with a good tag relevance score has also a good score due to its distance of the user's location, it is probable that the offer will be seen at the top of a search result.
1. To review the algorithm, please check **sharity.services.SharityRecommender**. 