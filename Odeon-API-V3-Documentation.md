## Host: https://api.odeon.co.uk

https://api.odeon.co.uk/3.0/api/top-films/

https://api.odeon.co.uk/3.0/api/new-films/

https://api.odeon.co.uk/3.0/api/coming-soon-films/

https://api.odeon.co.uk/3.0/api/recommended-films/

https://api.odeon.co.uk/3.0/api/all-cinemas/

https://api.odeon.co.uk/3.0/api/performance-attributes/

https://api.odeon.co.uk/3.0/api/film-attributes/

https://api.odeon.co.uk/3.0/api/get-offers/

https://api.odeon.co.uk/3.0/api/film-times/  params -> s, m

https://api.odeon.co.uk/3.0/api/all-current-active-films/

https://api.odeon.co.uk/3.0/booking_standard/booking-init params -> p, s, hasPassbookSupport = true

https://api.odeon.co.uk/3.0/booking_standard/selectseats

### /3.0/api/films-by-cinema/
* Method: POST

Params:

1. `s (Cinema ID)`
2. `date (Date 2016-02-22)`

***

### /3.0/api/film-details-with-cinemas
* Method: POST

Params:

1. `m (Movie ID)`


***

### /3.0/api/film-times/
* Method: POST

Params:

1. `s (Cinema ID)`
2. `m (Movie ID)`