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
       Link [Delegate Handle] to the [API Delegate]([Handle Function])
       Call the API function

       return;
    }

    void UEOS_Gameinstance::[Handle Function]([Handle Parameters])
    {
       Get the subsystem
       Get the interface(s)
       Unlink [API Delegate]([Handle Function])
       Reset [Delegate Handle] 
       Execute [BP Delegate]
       
       return;
     }

# Data Type

## [Delegate Handle]
These are Engine interal classes that discribes a delegate. We use them to store an [API delegate] (see later).
We define here the following documentation attributes:
* [Delegate Handle.Name] : The name of the delegate like "OnSessionCreated"

### Notation
* Instanciate `FDelagateHandle [Delegate Handle.Name]Delagatehandle`


## [API Delegate]
The API Delegates are classes that the server calls when he wants to send the result of a request (callback). They are provided under the Interfaces.
We will here take the exemple of `IOnlineSessionPtr::CreateSession()`.
We define here the following documentation attributes:
* [API Delegate.Name] : The name of the delegate like "OnLoginComplete"

### Link to a [Handle Function]
When the callback is fired, we need to execute a methode to handle the result. There we link a [Handle Function].
(*)

     Session->AddOnCreateSessionCompleteDelegate_Handle(FOnCreateSessionComplete::FDelegate::
				CreateUObject(this, &UEOS_Gameinstance::HandleCreateSessionCompleted));
We can here break down the elements:
* `AddOnCreateSessionCompleteDelegate_Handle` is the [API Delegate]
* `FOnCreateSessionComplete` will create a delegate with requested inputs with a [Handle Function] that matches these inputs. Therefore we use:
    
     FOnCreateSessionComplete::FDelegate::CreateUObject(this, &UEOS_Gameinstance::[Handle Function])

We need to store this in an [Delegate Handle].

     this->CreateSessionDelegateHandle = .. (*)

### Unlink from an [Handle Function]
When the session is created, we want to unlink this delegate in order to save some memory.

     Session->ClearOnCreateSessionCompleteDelegate_Handle(this->[Delegate Handle]);

### Notation
We usely have the following notation:
* Linking `Add[API Delegate.Name]Delegate_Handle`
* Delegate the [Handle Function] : `F[API Delegate.Name]`
* Unlinking `Clear[API Delegate.Name]Delegate_Handle`

## [Input Parameter]
These are Unreal Engine C++ conventions for methodes inputs. They handle both inputs and outputs of a Blueprint funcrion.
We define here the following documentation attributes:

* [Input Parameters.Name] : The name of the input like "OnLoginComplete", "Error Str", "LocalUserNum"
* [Input Parameters.Class] : The class of the input like `FDelegateEOSSessionCreated`, `bool`, `FString`

We use the following sytaxein the argument of an Blueprint exposed methode.

* Input: `const [BP_Input Parameter.Class] [BP_Input Parameter.Name], ...`
* Outputs `[BP_Input Parameter.Class] [BP_Input Parameter.Name]&, ..`


## [BP Delegate]
When the servers fires a delegate, we saw taht we cath it in th cpp code. At the moment, the blueprint isn´t able to notice that something happend. Therefore we can link a custom event to the function that will be executed by the cpp code, we the callback fires.

These delegates are classes that are initilasied by a macro according to the number of argument:
     
     DECLARE_DYNAMIC_DELEGATE_[Param]([BP Delegate.class], [BP Delegate.param_1.class], [BP Delegate.param_1.name],..)

[Param] is the number of arguement of the delegate. The engine made macros implements:
> OneParam
>TwoParams
>...
>HeightParams

## [Handle Function]
## [Handle Parameters]
## [BP Structs]
