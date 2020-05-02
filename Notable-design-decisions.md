### User
- is_following and has_saved return a list of tuples, where each tuple contains an object and a boolean instead of a dict.
- is_following, follow, unfollow, has_saved, save, and remove all take 1 or more instances of the allowed input types, as long as the input is iterable (if there is more than 1)

### General
- shared send function
- cached internal state
- pagination / offsets in returns (just ask for limit and try to return that many by internally paginating)
- large inputs (break input into size 50 chunks and ping spotify)