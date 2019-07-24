Sometimes when you're calling the Mountain Project Bot, you want a very specific result. I've added some operators to the bot so you can guide the search or modify the result how you expect it to be.

### Here is what is currently supported ([more are on the way](https://github.com/derekantrican/MountainProject/issues/20)):
*(All of these are case-insensitive)*

- `-area`: insists that the result will be an area. If only routes were found, then the bot will say that it didn't find anything
- `-route`: similar to above, insists that the result will be a route. If only areas were found, then the bot will say that it didn't find anything
- `-location:{location name}` (eg `!MountainProject Royale with Cheese -location:Niagara Glen`): requires that the bot to return only matches in that specific location. This is particularly useful when there could be multiple routes/areas with the same name (especially if you know there's a more popular one out there)
- `-grade:{grade system}` (eg `!MountainProject Send me on my Way -grade:uiaa`): converts the displayed grade into the requested system. The allowed systems are any of the ones listed on Mountain Project: https://www.mountainproject.com/international-climbing-grades