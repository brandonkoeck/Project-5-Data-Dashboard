# Web Development Project 5 - *Video Game Dashboard*

Submitted by: **Brandon Koeck**

This web app: **displays video game information on a dashboard with searching and filtering options.**

Time spent: **5** hours spent in total

## Required Features

The following **required** functionality is completed:

- [x] **The site has a dashboard displaying a list of data fetched using an API call**
  - The dashboard should display at least 10 unique items, one per row
  - The dashboard includes at least two features in each row
- [x] **`useEffect` React hook and `async`/`await` are used**
- [x] **The app dashboard includes at least three summary statistics about the data** 
  - The app dashboard includes at least three summary statistics about the data, such as:
    - *total games, average rating, and highest rating.*
- [x] **A search bar allows the user to search for an item in the fetched data**
  - The search bar **correctly** filters items in the list, only displaying items matching the search query
  - The list of results dynamically updates as the user types into the search bar
- [x] **An additional filter allows the user to restrict displayed items by specified categories**
  - The filter restricts items in the list using a **different attribute** than the search bar 
  - The filter **correctly** filters items in the list, only displaying items matching the filter attribute in the dashboard
  - The dashboard list dynamically updates as the user adjusts the filter

The following **optional** features are implemented:

- [x] Multiple filters can be applied simultaneously
- [ ] Filters use different input types
  - e.g., as a text input, a dropdown or radio selection, and/or a slider
- [ ] The user can enter specific bounds for filter values

The following **additional** features are implemented:

* [x] List anything else that you added to improve the site's functionality!
* [x] I implemented the ability to hover over text to see the full text in case of overflow.

## Video Walkthrough

Here's a walkthrough of implemented user stories:

<img src='https://github.com/user-attachments/assets/11a347e3-c97a-4bbf-bbfd-119fc6b884de' title='Video Walkthrough' width='' alt='Video Walkthrough' />

GIF created with [LiceCap](https://www.cockos.com/licecap/) for Windows

## Notes
1. Get IGDB API credentials from https://www.igdb.com/
2. Create a Twitch account and register an application at https://dev.twitch.tv/console/apps
3. Create a `.env` file in the root directory
4. Add the following:
   ```
   VITE_IGDB_CLIENT_ID=your_client_id_here
   VITE_IGDB_CLIENT_SECRET=your_client_secret_here
   ```
5. Run `npm install && npm run dev`


## License

    Copyright [2026] [Brandon Koeck]

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
