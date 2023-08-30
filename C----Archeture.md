This page is about the c++ online archeture of the project. Here will data types and writing conventions defined.

We define the `UFUNCTION()` macro to expose the function in Blueprint. We pass some additional flags for the engine.

## Subsystem and Interfaces
We retrive the online subsystem:

`IOnlineSubsystem* OnlineSubsystem = Online::GetSubsystem(this->GetWorld());`

Then according to what we want to do, we get the API Interfaces:

* Sessions : `IOnlineSessionPtr Session = OnlineSubsystem->GetSessionInterface();`
* Parties : `IOnlinePartyPtr Party = OnlineSubsystem->GetPartyInterface();`	
* Identity : `IOnlineIdentityPtr Identity = OnlineSubsystem->GetIdentityInterface();`
* User Cloud : `IOnlineUserCloudPtr UserCloud = OnlineSubsystem->GetUserCloudInterface();`
* Friends : `IOnlineFriendsPtr OnlineFriend = OnlineSubsystem->GetFriendsInterface()`

etc..

## The API functions

The Interfaces provides a range of functions that can be splitted in three category:
1. APIs call like `Identity->AutoLogin()`, `UserCloud->GetUserFileList()`, `OnlineFriend ->FindFriendSession()`, `Party->JoinParty()`,..
2. Adding a delegate for the asychronous tasks like `IdentityPtr->AddOnLogoutCompleteDelegate_Handle()`
3. Deleting the delegate after the callback like `IdentityPtr->ClearOnLogoutCompleteDelegate_Handle()`

## My Functions


