```js
store = {
  session: {},
  spotsState: 
      {
        spots: [{spotData1}, {spotData2}],
      },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  currentSpots: [{spotData1}, {spotData2}]
  reviewsState: {
    reviews: [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
    // When on the user's reviews, use the user slice.
    userReviews: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
  },
  bookingsState: {
    userBookings: {
      Bookings: [
        bookingData,
        Spot: {
          spotData,
        },
      ],
    },
    spotBookings: {
      Bookings: [
        bookingData,
      ],
    },
  },
};
```