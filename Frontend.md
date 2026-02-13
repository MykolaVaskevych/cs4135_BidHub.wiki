# Frontend Overview
The front page provides the user interface for interaction. Users can browse and auction items, upload items for auction, and manage orders.
# Main Pages
* Home page 
browse & search & filter auctions
* Auction page
bidding & browse the details of auctions
* Create listing Page
* Profile Page
Uses' address, Star items, Users' orders
* Orders Dashboard
* Admin Dashboard
# Behavior
During the auction, the page will automatically display the latest bids. Users must log in before placing a bid or creating a product listing.
# Interaction
When a user performs an action on the interface, the page sends a request to the system and updates the interface state based on the returned result.

During an auction, if the price changes, the page automatically refreshes to display the latest bid, ensuring that the information seen by the user is the currently valid state, without requiring manual page refresh.

For operations requiring permissions (such as bidding, creating an auction, managing orders, etc.), unlogged users will be prompted to log in before continuing; logged-in users can complete the corresponding process directly. The system will provide prompts based on the operation result, such as success, failure, or the need for further confirmation.