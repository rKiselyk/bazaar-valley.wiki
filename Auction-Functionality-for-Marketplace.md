# Purpose
This section of the wiki describes the addition of an auction feature to our existing marketplace. The auction allows sellers to list items for a dedicated period during which buyers can place real-time bids. The highest bidder at the end of the auction period wins the item.

# Technologies Used
- **Frontend**: React.js
- **Backend**: .NET Core REST API
- **Real-time Communication**: gRPC for streaming bid updates in real-time to connected clients.

# Auction Workflow
Detail each step of the auction process:

### Item Listing: 
- Sellers list an item for auction, specifying the starting bid and the duration of the auction.\
- Bid Placement: Buyers place bids in real-time. Each bid must be higher than the previous one.\
- Auction Close: At the end of the auction period, the system finalizes the highest bid as the winner.\
- Notification: Both the winner and the seller receive notifications about the auction outcome.\

# Test Cases
Provide examples of test cases to ensure functionality:

- Create Auction Test: Ensure that an auction can be successfully created with valid parameters.\
- Place Bid Test: Validate that the system accepts a higher bid and rejects a lower or equal bid than the current highest\
- Auction Expiry Test: Check that the auction closes correctly after the set duration.

# FAQs
Answer common questions about the auction functionality to aid understanding and troubleshooting.

# Contributing
Guide on how contributors can set up their development environment to work on this feature.

# Changelog
Maintain a log of changes made to the auction functionality, detailing version updates and feature enhancements.