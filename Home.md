# Welcome to the seabnb wiki!
## Database Schema:
![image](https://user-images.githubusercontent.com/79509501/180516649-c0a2c44f-5638-4f4d-969f-24e70490768a.png)

## seabnb Store Shape:
```js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
        optionalOrderedList: []
    }
}
```

## Features (in progress):
 * Spots
 * Users
