# **Introduction**

I moved from Auckland, New Zealand to Brunswick , Melbourne, Australia, 6 years ago. My parents (who live in Hamilton, NZ) and my parents-in-law (who live in Christchurch, NZ), are constantly asking me when I will move back home.

There are many considerations about where to move to (and when) if I do head back, but as my favourite food is sushi, which of the 4 largest New Zealand cities should I live in, out of Auckland, Wellington, Christchurch and Hamilton, if I want to live in the center city and maximize my options for eating sushi within a walk-able 1.5km zone, and where would be the optimum location to find a house or apartment so that I was living in the center of these venues?

I am only comparing the 4 largest cities in New Zealand to the City of Moreland (which encompasses Brunswick), as [Moreland's population size in 2016](https://www.moreland.vic.gov.au/about-us/our-city/demographics-and-data/profile-of-moreland/), of 162,558 would make it the [4th largest city in New Zealand](https://www.stats.govt.nz/information-releases/subnational-population-estimates-at-30-june-2016-provisional) at that time.

The population of each New Zealand city in 2016 was as follows:
* Auckland city: 1,614,300   
* Christchurch city: 375,000   
* Wellington city: 207,900   
* Hamilton city: 161,200   


I am using a 1.5 km search radius as I would like to live in the city centre and be able to easily walk from home to each restaurant.

Obviously the audience for this analysis is focused on my own needs, but is also valuable to anyone else who loves sushi and will be visiting these New Zealand cities.

# **Data**

I will use Foursquare API's "venue", "category ID" and location data to compare the availability of sushi restaurants in my local city of Brunswick, located in Moreland to the 4 largest cities in New Zealand: Auckland, Wellington, Christchurch and Hamilton.
The data on population size was gathered from the [Australian Bureau of Statistics' 2016 Census Data](https://www.abs.gov.au/websitedbs/D3310114.nsf/Home/2016%20QuickStats) and [Statistic New Zealand's 2016 Subnational Population Estimates](https://www.stats.govt.nz/information-releases/subnational-population-estimates-at-30-june-2016-provisional).
The restaurant data will be gathered only from venues within a radius of 1.5 km from the each cities' center coordinates, as defined by Foursquare.

# **Methodology** 

I used [Google Colab](https://colab.research.google.com/notebooks/intro.ipynb) to create the notebook for this project. All code was written in Python 3.0.

To find all of the sushi restaurants within a 1.5 km radius of the city centers, requests were made following the format:

url = 'https://api.foursquare.com/v2/venues/explore?&client_id={}&client_secret={}&v={}&near={}&limit={}&radius={}&categoryId={}'.format(CLIENT_ID,CLIENT_SECRET,VERSION,city,LIMIT,radius,"4bf58dd8d48988d1d2941735")

Where Limit was 100, radius was 1500, and the category ID was "4bf58dd8d48988d1d2941735" which codes for 'sushi' in Foursquare.

This request was repeated for each city and the results were put into a data frame containing each cities' sushi venues' name, latitude and longitude.

To determine which city had the most sushi restaurants within the defined 1.5km radius, the total result for each query was tallied.

The python folium library was then used to visualize the location of each sushi venue in each city.

To determine the location that would be best suited to find a house or apartment in each city that would be the most central to all of the sushi venues, the mean latitude and longitude of the sushi venues was determined and then added to the map of each city, with lines leading to each venue.

# **Results**

The number of sushi venues within a 1.5 km radius of the city center in each city were as follows:
* Brunswick (54)
* Auckland (46)
* Wellington (35)
* Hamilton (18)
* Christchurch (8)

The locations that would be most beneficial to find a house or apartment to minimize the average distance to each sushi location would be as follows:
* Brunswick [-37.789369092799696, 144.96825665600176]
* Auckland [-36.85871458790793, 174.76689561211802]
* Wellington [-41.287690684226455, 174.77693456845236]
* Christchurch [-43.535147979870764, 172.63369264456878]
* Hamilton [-43.535147979870764, 172.63369264456878]

# **Discussion**

For future analysis I would enhance the transparency of the requests by including the location of the "City Centre" as defined by Foursquare on the map, to make it more obvious.
Given the population size of Christchurch I would have expected it to contain more sushi venues. As it is the only city located within the South Island of New Zealand, perhaps the cultural demographics differ compared to those in the North Island, which could be looked into in future studies.


# **Conclusion** 
In conclusion, it seems that if I were to choose a city to live in based solely on the number of sushi restaurants close to the city center, I would be moving back to my old home town of Auckland, and based on the mean location of sushi restaurants, ideally looking for a place to live in Grafton. If I was looking to move closer to family as a secondary consideration, my parents will be happier than my partners', as Hamilton has more centrally located sushi restaurants than Christchurch.
