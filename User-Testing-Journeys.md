http://se-proj-main-env.eba-ntcgmzp3.us-west-2.elasticbeanstalk.com/

## Unlogged in Features
* Click on the map to view a zip code’s SerenityScore
* Search for a zip code’s SerenityScore in New York City
* Removing factors from the donut chart of Serenity Factors on search results page

## Logged in Features
* Log in to one of the test accounts
* Rating Zip Codes:
> 1. Search for a zip code in New York City
> 2. Submit a grade for the zip code (A-G)
> 3. View the updated user score and overall SerenityScore for that zip code
* Forum:
> 1. Navigate to the Forum Page
> 2. Select a Borough
> 3. Select an active forum if there is one
> 4. Add a forum post to the active forum, or create a new a new active forum by adding a forum post for a new zip code
> 5. Add a comment to the forum post you created
> 6. Add a comment to a forum post you did not create

## What Not To Test
* Register new account
* Public Google API Key (please)
* Rate limit on reviewing zip codes and forum posting/commenting
* Each borough’s brief description has not been written, so please disregard the default text: “This is a longer card with supporting text …”
* Selecting a zip code for making a new forum post is not filtered by boroughs
* It is possible to load a page for a zip code within the wrong borough, and error handling for this is on our roadmap. It is still impossible to create posts for illegitimate zip codes.
