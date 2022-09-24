**EXPO GO URL:** exp://exp.host/@lukasmod/lm-gitcheck

App partially powered by ignite  [InfiniteRed/Ignite](https://github.com/infinitered/ignite)

### Libraries

* expo
* eslint, prettier, husky, typescript
* react-navigation 6
* mobx (root for multiple stores, local stores instead useState)
* typescript
* apisauce

### Features

* scroll list with repositories (free github REST api, there is a time limit so if its reached, please wait a moment)
* repositories are fetched while scrolling (pagination), showing loader while loading
* search input uses lodash.debounce function to reduce number of get requests while typing 
* pull to refresh for search list
* press on item to navigate to post details
* error and empty states
* custom fonts, icon, splash screen
* header created with react-navigation

<img src="https://lh3.googleusercontent.com/d/1eEWZqAoARo4ayHxGugUOXzoQG7U9i0RR" alt="search results" width="300">
<img src="https://lh3.googleusercontent.com/d/1XNRzrFvO43--PolsHSWpwhpXLCRsOwKE" alt="details" width="300">
<img src="https://lh3.googleusercontent.com/d/1oBcL3uXCP-D5mY92BrPb8i4GCo7pbKVv" alt="no results" width="300">

