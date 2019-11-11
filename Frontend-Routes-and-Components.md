### The component hierarchy:
* Root  
  * App 
    * NavBar
    * Main Component 
    * Footer

These routes will be defined in `App`. Their corresponding components will be rendered between `NavBar` and `Footer`. 

* `/` - main path  
---
* `/login` -SessionForm
* `/signup` -SessionForm
---
* `/campsites` - CampsiteIndex composed of CampsiteIndexItem
* `/campsites/new` -CampsiteForm
* `/campsites/:campsiteId` -CampsiteShow and also ReviewIndex
* `/campsites/:campsiteId/edit` -CampsiteForm
---
* `/bookings/new` -BookingForm
* `/bookings/:bookingId` -BookingShow
* `/bookings/:bookingId/edit` -BookingForm