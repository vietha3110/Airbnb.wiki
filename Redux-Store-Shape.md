# Airbnb Store Shape 

``` js 
store = {

  session: {user: {} }, 

  spots: {
    allSpots: {
     [spotId]: {
       spotData,
    }, 
    singleSpot: {
       spotData,
       SpotImages: [imagesData],
       Owner: {
         ownerData,
       },
  }, },

  reviews: {spot: {[reviewId]: {
      reviewData,
      User: {
        userData,
      },     
      ReviewImages: [imagesData],
    }}
};
```