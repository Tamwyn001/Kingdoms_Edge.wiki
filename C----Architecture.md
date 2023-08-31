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
There are two types of functions:
1. Instantaneous
2. Asynchronous with callbacks

### Instantaneous
They read the cached data like getting the cached friend list, avatars, user files. There is also functions like IsPlayerLoggedIn etc.
Here we just get the online subsytem, get the desired interface, call the function in the API and return the values.

### Asynchronous 
These functions need to send request to the EOS servers and because of the latency can't directly return a value. Therefore we asign delegated functions, that will be fiered when the server responds. Exemple of asynchronous functions are `CreateParty()` , `SearchEOSSession()`, `WriteSavegameObjectAsEOSUserFile()`.

Here is the architechture:

    void UEOS_Gameinstance::[BP Exposed Function](FTamBP[BP Delegate.Name], [Input Parameters])
    {
       Get the subsystem
       Get the interface(s)

       Link [BP Delegate]
       Link [Delegate Handle] to the [API Delegate] with the [Handle Function]
       Call the API function

       return;
    }

    void UEOS_Gameinstance::[Handle Function]([Handle Parameters])
    {
       Get the subsystem
       Get the interface(s)
       Unlink [Delegate Handle] 
       Reset [Delegate Handle] 
       Execute [BP Delegate]
       
       return;
     }

# Data Type
## [API Delegate]
## [Delegate Handle]
## [Input Parameters]
## [BP Delegate]
## [Handle Function]
## [Handle Parameters]
## [BP Structs]
