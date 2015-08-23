Welcome to the PopularMovies wiki!

![](https://photos-1.dropbox.com/t/2/AAApG3TBtXCx53P6potTp1ye1ywgShKNTkVXHCwgvJ5r5A/12/70166221/png/32x32/1/1440363600/0/2/device-2015-08-23-202840.png/CM3NuiEgAigC/6oSRtQzqtSTFJHpWw3vpZgjyU7oVJ4iBFaN6g1MUDSc?size=1024x768&size_mode=2)![](https://photos-1.dropbox.com/t/2/AABBjZMyY3xWGMRKos20VVh9nhZ_YQLyxQ2g-JVDxuCggQ/12/70166221/png/32x32/1/1440363600/0/2/device-2015-08-23-202918.png/CM3NuiEgAigC/9lf2u3vJWkZt_arQLdMQUG5L72WbNBB5PBDBThQemUw?size=1024x768&size_mode=2)

This is an educational project for the Android Developer Nanodegree by Udacity.

The app is using themoviedb.org API to fetch data for movies.

Upon launch, the app present the user with an grid arrangement of movie posters. 
The user to change sort order via a setting to be by most popular, or by highest-rated movies.

The user can tap on a movie poster and transition to a details screen with additional information such as:
-original title,movie poster image thumbnail,A plot synopsis (called overview in the api),user rating (called vote_average in the api) and a release date.

If you don’t already have an account, you will need to create one in order to request an API Key.
In your request for a key, state that your usage will be for educational/non-commercial use. You will also need to provide some personal information to complete the request. Once you submit your request, you should receive your key via email shortly after.
In order to request popular movies you will want to request data from the /discover/movie endpoint. An API Key is required.
Once you obtain your key, you append it to your HTTP request as a URL parameter like so:
http://api.themoviedb.org/3/discover/movie?sort_by=popularity.desc&api_key=[YOUR API KEY]
You will extract the movie id from this request. You will need this in subsequent requests.


The app is using [Picasso](http://www.google.com/url?q=http%3A%2F%2Fsquare.github.io%2Fpicasso%2F&sa=D&sntz=1&usg=AFQjCNFXCYqJYro4nX9gxkKxRdiTs5BZ_w) to fetch the thumbnails and bind them to a ImageView. 

**A note on resolving poster paths with themoviedb.org API**

You will notice that the API response provides a relative path to a movie poster image when you request the metadata for a specific movie.
For example, the poster path return for Interstellar is “/nBNZadXqJSdt05SHLqgT0HuC5Gm.jpg”
You will need to append a base path ahead of this relative path to build the complete url you will need to fetch the image using Picasso.
It’s constructed using 3 parts:
The base URL will look like: [http://image.tmdb.org/t/p/](http://image.tmdb.org/t/p/).
Then you will need a ‘size’, which will be one of the following: "w92", "w154", "w185", "w342", "w500", "w780", or "original". For most phones we recommend using “w185”.
And finally the poster path returned by the query, in this case “/nBNZadXqJSdt05SHLqgT0HuC5Gm.jpg”
Combining these three parts gives us a final url of 
[http://image.tmdb.org/t/p/w185//nBNZadXqJSdt05SHLqgT0HuC5Gm.jpg](http://image.tmdb.org/t/p/w185//nBNZadXqJSdt05SHLqgT0HuC5Gm.jpg)
 
This is also explained explicitly in the API documentation for [/configuration](http://www.google.com/url?q=http%3A%2F%2Fdocs.themoviedb.apiary.io%2F%23reference%2Fconfiguration%2Fconfiguration%2Fget%3Fconsole%3D1&sa=D&sntz=1&usg=AFQjCNGAi4SQbRuToHKJAO_F7oS82m09EA).

The main gridview is made with a [RecyclerView](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCEQFjAAahUKEwiZ3dPT_L_HAhWIVxoKHSh9Bss&url=https%3A%2F%2Fdeveloper.android.com%2Freference%2Fandroid%2Fsupport%2Fv7%2Fwidget%2FRecyclerView.html&ei=piPaVZnyBIivaaj6mdgM&usg=AFQjCNGX59895iIU1mqDiO6qNJ-c-_SlGA&sig2=Lvt9WHeA3UhbiMJoKnhCXQ) containing [CardView](https://developer.android.com/training/material/lists-cards.html) elements. The onItemClick functions are inside the ViewHolder class for the adapter instead of on BindView.

To make the RecyclerView adapter handle the Cursor functionality, I am using the following code: https://gist.github.com/quanturium/46541c81aae2a916e31d 