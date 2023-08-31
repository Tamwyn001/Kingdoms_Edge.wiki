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

## My own functions
There are two types of functions:
1. Instantaneous
2. Asynchronous with callbacks

### ⏩ Instantaneous
They read the cached data like getting the cached friend list, avatars, user files. There is also functions like IsPlayerLoggedIn etc.
Here we just get the online subsytem, get the desired interface, call the function in the API and return the values.

### 🕐 Asynchronous 
These functions need to send request to the EOS servers and because of the latency can't directly return a value. Therefore we asign delegated functions, that will be fiered when the server responds. Exemple of asynchronous functions are `CreateParty()` , `SearchEOSSession()`, `WriteSavegameObjectAsEOSUserFile()`.

Here is the architechture:

    void UEOS_Gameinstance::[BP Exposed Function]([[BP Delegate]](https://github.com/Tamwyn001/Kingdoms_Edge/wiki/Cpp-Architecture#bp-delegate), [[Input Parameters]](https://github.com/Tamwyn001/Kingdoms_Edge/wiki/Cpp-Architecture#input-parameter))
    {
       Get the subsystem
       Get the interface(s)

       [Link [BP Delegate]](https://github.com/Tamwyn001/Kingdoms_Edge/wiki/Cpp-Architecture#%EF%B8%8F-linking-a-bp-delegate)
       [Link [Delegate Handle] to the [API Delegate]([Handle Function])](https://github.com/Tamwyn001/Kingdoms_Edge/wiki/Cpp-Architecture#%EF%B8%8F--link-to-a-handle-function)
       Call the API function

       return;
    }

    void UEOS_Gameinstance::[Handle Function]([Handle Parameters])
    {
       Get the subsystem
       Get the interface(s)
       [Unlink [API Delegate]([Handle Function])](https://github.com/Tamwyn001/Kingdoms_Edge/wiki/Cpp-Architecture#--unlink-from-an-handle-function)
       [Reset [Delegate Handle] ](https://github.com/Tamwyn001/Kingdoms_Edge/wiki/Cpp-Architecture#free-memory)
       [Execute [BP Delegate]](https://github.com/Tamwyn001/Kingdoms_Edge/wiki/Cpp-Architecture#--executing-a-bp-delegate)
       
       return;
     }

Sometimes the [Handle Function] isn´t bound to an [API Delegate] but passed directly as arguemnt of the API function. This is the case of most `Party` functions:

     DelegateJoinPartyCompleted = OnJoined;
				if (!Party->JoinParty(
					*UserId,
					PartyToJoin.GetParty(),
					FOnJoinPartyComplete::CreateLambda([this](
						[Input Params]) {[BP Delegate] execution, ...})))

More explanation in [Handle Function].

# 📊 Data Type

## 📩 [Delegate Handle]
These are Engine interal classes that discribes a delegate. We use them to store an [API delegate] (see later).
We define here the following documentation attributes:
* [Delegate Handle.Name] : The name of the delegate like "OnSessionCreated"

### 🖊️ Notation
* Instanciate `FDelagateHandle [Delegate Handle.Name]Delagatehandle`

### Free Memory
After a callback we need to free some memory. To empty this delegate we use:

     FDelegateHandle::Reset()

## 📬 [API Delegate]
The API Delegates are classes that the server calls when he wants to send the result of a request (callback). They are provided under the Interfaces.
We will here take the exemple of `IOnlineSessionPtr::CreateSession()`.
We define here the following documentation attributes:
* [API Delegate.Name] : The name of the delegate like "OnLoginComplete"

### 🖇️  Link to a [Handle Function]
When the callback is fired, we need to execute a methode to handle the result. There we link a [Handle Function].
(*)

     Session->AddOnCreateSessionCompleteDelegate_Handle(FOnCreateSessionComplete::FDelegate::
				CreateUObject(this, &UEOS_Gameinstance::HandleCreateSessionCompleted));
We can here break down the elements:
* `AddOnCreateSessionCompleteDelegate_Handle` is the [API Delegate]
* `FOnCreateSessionComplete` will create a delegate with requested inputs with a [Handle Function] that matches these inputs. Therefore we use:
    
     FOnCreateSessionComplete::FDelegate::CreateUObject(this, &UEOS_Gameinstance::[Handle Function])

> 🔥 Note that the linking is as explicitely written `Add`ed to all the linked functions, this means whenn calling two time the linking, the linked function will be called twice when the callback is fired. Therfore don´t forget to clear [Delegate Handle] from the [API Delegate] before linking a new [Handle Function].

We need to store this in an [Delegate Handle].

     this->CreateSessionDelegateHandle = .. (*)

### 📎  Unlink from an [Handle Function]
When the session is created, we want to unlink this delegate in order to save some memory.

     Session->ClearOnCreateSessionCompleteDelegate_Handle(this->[Delegate Handle]);



### 🖊️ Notation
We usely have the following notation:
* Linking `Add[API Delegate.Name]Delegate_Handle`
* Delegate the [Handle Function] : `F[API Delegate.Name]`
* Unlinking `Clear[API Delegate.Name]Delegate_Handle`

## [Input Parameter]
These are Unreal Engine C++ conventions for methodes inputs. They handle both inputs and outputs of a Blueprint funcrion.
We define here the following documentation attributes:

* [Input Parameters.Name] : The name of the input like "OnLoginComplete", "Error Str", "LocalUserNum"
* [Input Parameters.Class] : The class of the input like `FDelegateEOSSessionCreated`, `bool`, `FString`

### 🖊️ Notation
We use the following syntaxe for the of an Blueprint exposed arguements.

* Input: `const [BP_Input Parameter.Class] [BP_Input Parameter.Name], ...` For other than `bool`, `unit32`, `FString`and all those "native" classes, I recommand to use a ref `&`. The const is in this case important, otherwise it will be interprated as an input.
* Outputs `[BP_Input Parameter.Class] [BP_Input Parameter.Name]&, ..`


## [BP Delegate]
![image](https://github.com/Tamwyn001/Kingdoms_Edge/assets/50194395/7d82d51e-cb23-4245-b2d1-33cf56e136b6)

When the servers fires a delegate, we saw taht we cath it in th cpp code. At the moment, the Blueprint isn´t able to notice that something happend. Therefore we can link a custom event to the function that will be executed by the cpp code, we the callback fires.

There are usealy declared after all the `[BP Strutc]`s and `[BP Enum]`s as there goal is to pass such infos to the Blueprint.

We define here the following documentation attributes:
* [BP Delegate.name] : The name of the delegate like "EOSSessionCreated"
* [BP Delegate.class] : The class of the delegate in form `FDelegate[BP Delegate.name]`
* [BP Delegate.var] : The variable name of the delegate in form `Delegate[BP Delegate.name]`
* [BP Delegate.param_i.class] : The class of an arguement of the delegate like `bool`, `FUniqueNetIdRepl &`
* [BP Delegate.param_i.name] : The name of the argument of the delegate like "Result"


These delegates are classes that are declared by a macro according to the number of argument:
     
     DECLARE_DYNAMIC_DELEGATE_[NumParam]([BP Delegate.class], [BP Delegate.param_1.class], [BP Delegate.param_1.name], [BP Delegate.param_2.class], [BP Delegate.param_2.name], ..)

[NumParam] is the number of arguement of the delegate. The engine made the following macros implementations:
* `OneParam`
* `TwoParams`
* ...
* `HeightParams`

We then need to instanciate the delegate in the class after the declaration:

     UPROPERTY()
     [BP Delegate.class] [BP Delegate.var];

### 🖇️ Linking a [BP Delegate]
To link the delegate we need to pass a reference to a Blueprint custom event with the same signature (= arguments) as the [BP Delegate].
Useally these Delegates are linked just before calling an API function and after a successfull get of the interface:
     
     void UEOS_Gameinstance::CreateEOSSession(const FDelegateEOSSessionCreated OnSessionCreated, ...)
     {
          IOnlineSubsystem* OnlineSubsystem = Online::GetSubsystem(this->GetWorld());
          IOnlineSessionPtr Session = OnlineSubsystem->GetSessionInterface();
          
          DelegateEOSSessionCreated = OnSessionCreated;
          Bind [API Delegate]
          
          Session->CreateSession(..);
     }

Where:

* `FDelegateEOSSessionCreated OnSessionCreated` is an [BP Delegate.class] with its [BP Delegate.var] exposed to the Blueprint.
* `DelegateEOSSessionCreated` is the [BP Delegate.class] interal to the cpp code.

This means, the linking is just the direct set of the cpp varaible by the BP exposed delegate so we don´t need to clear the delegate after the execution then the populated variable is unique. Will not be called twice as [API Delegate] could do. 
		
### 📯  Executing a [BP Delegate]
Once the delegate bound and the API function executed we can notify the Blueprint when the [Function Handle] is called back by the [API Delegate] from the EOS server.

Usealy the [BP Delegate] parameters are the arguements of the [Function Handle]. Sometimes the signature of the [API Delegate] are a bit useless to return to the Blueprint so we don´t pass them to the [BP Delegate].
The syntax to execute the delegate is:

     void UEOS_Gameinstance::HandleCreateSessionCompleted(const FName SessionName, const bool bWasSuccessful)
     {
	  ...
	  DelegateEOSSessionCreated.ExecuteIfBound(bWasSuccessful,-1);
     }

Where here the `[BP Delegate.param_1.class]` was a `bool `and `[BP Delegate.param_2.class]` an `int32`.

## 📮 [Handle Function]
These are the c++ linked functions to the [API Delegate] that recieve the callback from the EOS servers. They are not Blueprint exposed.
Her parameters must fit the signature of the [API Delegate]. They are used to fire the [BP Delegate] to let the blueprint know of the callback of the EOS Server.
They are usely declared after all the `UFUNCTION()`s and next to the `FDelegateHandle` that will store the delegate created from the linking of 
[Handle Function] to the [API Delegate].

We define here the following documentation attributes:
* [Handle Function.name] : The friendly name of the function like "OnSessionCreated"

In the corps of the definition we can find the unlinking of the [API Delegates] and the execution of the [BP Delegates].
### 🖊️ Notation

     void Handle[Handle Function.name]Complete(params);

and,

     void UEOS_Gameinstance::Handle[Handle Function.name]Complete(params)
     {...}

As sayed in the architecture tab, the [Handle Function] is sometimes not explicitely declared but passed directly as a parameter of the functions. If the API Function explicitely need an `FDelegateHandle` in the arguements, we skip the linking with the [API Delegate] and pass the [Handle Function] definition in the arguement.

	CreateParty(Params..., FOnJoinPartyComplete::CreateLambda([this]([Input Parameters]) {[Handle Function] corps like calling the [BP Delegate]...
						})));

No [API Delegate] unlinking is necessary as we didn´t linked anything.

## 🧾 [BP Struct]
The Blueprint Structures are used to expose or pass variables that are not supposed to be exposed. They are defined in the header `.h`.

The main use is to pass informations inside a [BP Delegate] like `FTamBPOnlinePartyId`, `FTamBPOnlineFriend`, `FTamBPSessionSearchResultInfos` etc that can be later called by other Blueprint functions. Sometimes the content od structure isn´t editable in Blueprint.

We define here the following documentation attributes:
* [BP Struct.name] : The name of the struct like "UserOnlineAccount"
* [BP Struct.class] : The actual struct class in form `TamBP[BP Struct.name]`
### 🖊️ Notation 
To decalre a struct we can just 

     STRUCT(BlueprintType)
          struct [BP Struct.class]
     {
	 GENERATED_USTRUCT_BODY()
     ...
     };

In the previous code we have:
* `STRUCT(BlueprintType)` is the engine macro to define a Blueprint exposed structure as we normaly find in the editor
* `GENERATED_USTRUCT_BODY()` is requierd by the compiler.

And to instanciate:

     [BP Struct.class] MyStruct;


Here is the exemple for the online account:

     STRUCT(BlueprintType)
     struct FTamBPUserOnlineAccount
     {
	 GENERATED_USTRUCT_BODY()
     public:
	 TSharedPtr<FUserOnlineAccount> UserAccountInfo;

	 FTamBPUserOnlineAccount()
	 {}
	 FTamBPUserOnlineAccount(TSharedPtr<FUserOnlineAccount> UserAccount)
	 {
	      UserAccountInfo = UserAccount;
	 }
     };

That we can later pass to the `GetuserInfos()` Blueprint function to retrive the nickname for exemple.

We have
* `FTamBPUserOnlineAccount` is the [BP Struct.class]
* `TSharedPtr<FUserOnlineAccount> UserAccountInfo` is the content of the struct. We can add as much variable as we wish. If we want to expose these variables in Blueprint, we can use the macro `UPROPERTY(BlueprintReadWrite, EditAnywhere)` on the line before. A good exemple is the `FTamBPSessionSettings`.
* `FTamBPUserOnlineAccount()` is the constructor. It´s sometimes usefull to "transform" a cpp class to an exposed structure inside a [Handle Function] before passing it to the [BP Delegate] like:

     [BP Delegate].ExecuteIfBound(TamBPUserOnlineAccount(Identity->GetUserAccount(..))).

## 🔖  Blueprint exposed enums
After the complition of an API function callback, the servers somethimes tells us in form of an enumeration if the callstack was sucessfully executed and the specification of the execution.
For exemple we have after a member leaves a party as exiting reason:
* Unknow
* Left
* Removed
* Kicked

The engine allready has his own enums for it, so we just need to create Blueprint exposed enums that can translate it and pass infos to the Blueprint.

We define here the following documentation attributes:
* [BP Enum.name] : The name of the struct like "MemberExitedReason". We usealy take the engie enum class and removes the E at the front.
* [BP Enum.class] : Tha actual enum class in form of `ETamBP[BP Enum.name]`
## 🖊️ Notation

     UENUM(BlueprintType)
     enum class ETamBPMemberExitedReason : uint8

     {
	Unknown= static_cast<uint8>(EMemberExitedReason::Unknown),
	Left = static_cast<uint8>(EMemberExitedReason::Left),
	Removed = static_cast<uint8>(EMemberExitedReason::Removed),
	Kicked = static_cast<uint8>(EMemberExitedReason::Kicked)
     };

To oparate the translation we cast the value of the source enum to an `uint8`. It´s kind of trival 😄.
