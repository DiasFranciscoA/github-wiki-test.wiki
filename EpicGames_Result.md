<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Heading">Heading

  This function is used to do something.
  Note that it may also do something.

|EpicGames Result Constant|Description|
|----|----|
|`EpicGames_Success`|Successful result. no further error processing needed|
|`EpicGames_NoConnection`|Failed due to no connection|
|`EpicGames_InvalidCredentials`|Failed login due to invalid credentials|
|`EpicGames_InvalidUser`|Failed due to invalid or missing user|
|`EpicGames_InvalidAuth`|Failed due to invalid or missing authentication token for user (e.g. not logged in)|
|`EpicGames_AccessDenied`|Failed due to invalid access|
|`EpicGames_MissingPermissions`|If the client does not possess the permission required|
|`EpicGames_Token_Not_Account`|If the token provided does not represent an account|
|`EpicGames_TooManyRequests`|Throttled due to too many requests|
|`EpicGames_AlreadyPending`|Async request was already pending|
|`EpicGames_InvalidParameters`|Invalid parameters specified for request|
|`EpicGames_InvalidRequest`|Invalid request|
|`EpicGames_UnrecognizedResponse`|Failed due to unable to parse or recognize a backend response|
|`EpicGames_IncompatibleVersion`|Incompatible client for backend version|
|`EpicGames_NotConfigured`|Not configured correctly for use|
|`EpicGames_AlreadyConfigured`|Already configured for use.|
|`EpicGames_NotImplemented`|Feature not available on this implementation|
|`EpicGames_Canceled`|Operation was canceled (likely by user)|
|`EpicGames_NotFound`|The requested information was not found|
|`EpicGames_OperationWillRetry`|An error occurred during an asynchronous operation, and it will be retried. Callbacks receiving this result will be called again in the future.|
|`EpicGames_NoChange`|The request had no effect|
|`EpicGames_VersionMismatch`|The request attempted to use multiple or inconsistent API versions|
|`EpicGames_LimitExceeded`|A maximum limit was exceeded on the client, different from `EpicGames_TooManyRequests`|
|`EpicGames_Disabled`|Feature or client ID performing the operation has been disabled.|
|`EpicGames_DuplicateNotAllowed`|Duplicate entry not allowed|
|`EpicGames_MissingParameters_DEPRECATED`|Required parameters are missing. DEPRECATED: This error is no longer used.|
|`EpicGames_InvalidSandboxId`|Sandbox ID is invalid|
|`EpicGames_TimedOut`|Request timed out|
|`EpicGames_PartialResult`|A query returned some but not all of the requested results.|
|`EpicGames_Missing_Role`|Client is missing the white-listed role|
|`EpicGames_Missing_Feature`|Client is missing the white-listed feature|
|`EpicGames_Invalid_Sandbox`|The sandbox given to the backend is invalid|
|`EpicGames_Invalid_Deployment`|The deployment given to the backend is invalid|
|`EpicGames_Invalid_Product`|The product ID specified to the backend is invalid|
|`EpicGames_Invalid_ProductUserID`|The product user ID specified to the backend is invalid|
|`EpicGames_ServiceFailure`|There was a failure with the backend service|
|`EpicGames_CacheDirectoryMissing`|Cache directory is not set in platform options.|
|`EpicGames_CacheDirectoryInvalid`|Cache directory is not accessible.|
|`EpicGames_InvalidState`|The request failed because resource was in an invalid state|
|`EpicGames_RequestInProgress`|Request is in progress|
|`EpicGames_Auth_AccountLocked`|Account locked due to login failures|
|`EpicGames_Auth_AccountLockedForUpdate`|Account locked by update operation.|
|`EpicGames_Auth_InvalidRefreshToken`|Refresh token used was invalid|
|`EpicGames_Auth_InvalidToken`|Invalid access token, typically when switching between backend environments|
|`EpicGames_Auth_AuthenticationFailure`|Invalid bearer token|
|`EpicGames_Auth_InvalidPlatformToken`|Invalid platform token|
|`EpicGames_Auth_WrongAccount`|Auth parameters are not associated with this account|
|`EpicGames_Auth_WrongClient`|Auth parameters are not associated with this client|
|`EpicGames_Auth_FullAccountRequired`|Full account is required|
|`EpicGames_Auth_HeadlessAccountRequired`|Headless account is required|
|`EpicGames_Auth_PasswordResetRequired`|Password reset is required|
|`EpicGames_Auth_PasswordCannotBeReused`|Password was previously used and cannot be reused|
|`EpicGames_Auth_Expired`|Authorization code/exchange code has expired|
|`EpicGames_Auth_ScopeConsentRequired`|Consent has not been given by the user|
|`EpicGames_Auth_ApplicationNotFound`|The application has no profile on the backend|
|`EpicGames_Auth_ScopeNotFound`|The requested consent wasn't found on the backend|
|`EpicGames_Auth_AccountFeatureRestricted`|This account has been denied access to login|
|`EpicGames_Auth_PinGrantCode`|Pin grant code initiated|
|`EpicGames_Auth_PinGrantExpired`|Pin grant code attempt expired|
|`EpicGames_Auth_PinGrantPending`|Pin grant code attempt pending|
|`EpicGames_Auth_ExternalAuthNotLinked`|External auth source did not yield an account|
|`EpicGames_Auth_ExternalAuthRevoked`|External auth access revoked|
|`EpicGames_Auth_ExternalAuthInvalid`|External auth token cannot be interpreted|
|`EpicGames_Auth_ExternalAuthRestricted`|External auth cannot be linked to his account due to restrictions|
|`EpicGames_Auth_ExternalAuthCannotLogin`|External auth cannot be used for login|
|`EpicGames_Auth_ExternalAuthExpired`|External auth is expired|
|`EpicGames_Auth_ExternalAuthIsLastLoginType`|External auth cannot be removed since it's the last possible way to login|
|`EpicGames_Auth_ExchangeCodeNotFound`|Exchange code not found|
|`EpicGames_Auth_OriginatingExchangeCodeSessionExpired`|Originating exchange code session has expired|
|`EpicGames_Auth_PersistentAuth_AccountNotActive`|The account has been disabled and cannot be used for authentication|
|`EpicGames_Auth_MFARequired`|MFA challenge required|
|`EpicGames_Auth_ParentalControls`|Parental locks are in place|
|`EpicGames_Auth_NoRealId`|Korea real ID association required but missing|
|`EpicGames_Friends_InviteAwaitingAcceptance`|An outgoing friend invitation is waiting acceptance; sending another invite to the same user is erroneous|
|`EpicGames_Friends_NoInvitation`|There is no friend invitation to accept/reject|
|`EpicGames_Friends_AlreadyFriends`|Users are already friends, so sending another invite is erroneous|
|`EpicGames_Friends_NotFriends`|Users are not friends, so deleting the friend is erroneous|
|`EpicGames_Friends_TargetUserTooManyInvites`|Remote user has too many invites to receive new invites|
|`EpicGames_Friends_LocalUserTooManyInvites`|Local user has too many invites to send new invites|
|`EpicGames_Friends_TargetUserFriendLimitExceeded`|Remote user has too many friends to make a new friendship|
|`EpicGames_Friends_LocalUserFriendLimitExceeded`|Local user has too many friends to make a new friendship|
|`EpicGames_Presence_DataInvalid`|Request data was null or invalid|
|`EpicGames_Presence_DataLengthInvalid`|Request contained too many or too few unique data items, or the request would overflow the maximum amount of data allowed|
|`EpicGames_Presence_DataKeyInvalid`|Request contained data with an invalid key|
|`EpicGames_Presence_DataKeyLengthInvalid`|Request contained data with a key too long or too short|
|`EpicGames_Presence_DataValueInvalid`|Request contained data with an invalid value|
|`EpicGames_Presence_DataValueLengthInvalid`|Request contained data with a value too long|
|`EpicGames_Presence_RichTextInvalid`|Request contained an invalid rich text string|
|`EpicGames_Presence_RichTextLengthInvalid`|Request contained a rich text string that was too long|
|`EpicGames_Presence_StatusInvalid`|Request contained an invalid status state|
|`EpicGames_Ecom_EntitlementStale`|The entitlement retrieved is stale, re-query for updated information|
|`EpicGames_Ecom_CatalogOfferStale`|The offer retrieved is stale, re-query for updated information|
|`EpicGames_Ecom_CatalogItemStale`|The item or associated structure retrieved is stale, re-query for updated information|
|`EpicGames_Ecom_CatalogOfferPriceInvalid`|The one or more offers has an invalid price. This may be caused by the price setup.|
|`EpicGames_Ecom_CheckoutLoadError`|The checkout page failed to load|
|`EpicGames_Sessions_SessionInProgress`|Session is already in progress|
|`EpicGames_Sessions_TooManyPlayers`|Too many players to register with this session|
|`EpicGames_Sessions_NoPermission`|Client has no permissions to access this session|
|`EpicGames_Sessions_SessionAlreadyExists`|Session already exists in the system|
|`EpicGames_Sessions_InvalidLock`|Session lock required for operation|
|`EpicGames_Sessions_InvalidSession`|Invalid session reference|
|`EpicGames_Sessions_SandboxNotAllowed`|Sandbox ID associated with auth didn't match|
|`EpicGames_Sessions_InviteFailed`|Invite failed to send|
|`EpicGames_Sessions_InviteNotFound`|Invite was not found with the service|
|`EpicGames_Sessions_UpsertNotAllowed`|This client may not modify the session|
|`EpicGames_Sessions_AggregationFailed`|Backend nodes unavailable to process request|
|`EpicGames_Sessions_HostAtCapacity`|Individual backend node is as capacity|
|`EpicGames_Sessions_SandboxAtCapacity`|Sandbox on node is at capacity|
|`EpicGames_Sessions_SessionNotAnonymous`|An anonymous operation was attempted on a non anonymous session|
|`EpicGames_Sessions_OutOfSync`|Session is currently out of sync with the backend, data is saved locally but needs to sync with backend|
|`EpicGames_Sessions_TooManyInvites`|User has received too many invites|
|`EpicGames_Sessions_PresenceSessionExists`|Presence session already exists for the client|
|`EpicGames_Sessions_DeploymentAtCapacity`|Deployment on node is at capacity|
|`EpicGames_Sessions_NotAllowed`|Session operation not allowed|
|`EpicGames_Sessions_PlayerSanctioned`|Session operation not allowed|
|`EpicGames_PlayerDataStorage_FilenameInvalid`|Request filename was invalid|
|`EpicGames_PlayerDataStorage_FilenameLengthInvalid`|Request filename was too long|
|`EpicGames_PlayerDataStorage_FilenameInvalidChars`|Request filename contained invalid characters|
|`EpicGames_PlayerDataStorage_FileSizeTooLarge`|Request operation would grow file too large|
|`EpicGames_PlayerDataStorage_FileSizeInvalid`|Request file length is not valid|
|`EpicGames_PlayerDataStorage_FileHandleInvalid`|Request file handle is not valid|
|`EpicGames_PlayerDataStorage_DataInvalid`|Request data is invalid|
|`EpicGames_PlayerDataStorage_DataLengthInvalid`|Request data length was invalid|
|`EpicGames_PlayerDataStorage_StartIndexInvalid`|Request start index was invalid|
|`EpicGames_PlayerDataStorage_RequestInProgress`|Request is in progress|
|`EpicGames_PlayerDataStorage_UserThrottled`|User is marked as throttled which means he can't perform some operations because limits are exceeded.|
|`EpicGames_PlayerDataStorage_EncryptionKeyNotSet`|Encryption key is not set during SDK init.|
|`EpicGames_PlayerDataStorage_UserErrorFromDataCallback`|User data callback returned error (EpicGames_PlayerDataStorage_EWriteResult::EpicGames_WR_FailRequest or EpicGames_PlayerDataStorage_EReadResult::EpicGames_RR_FailRequest)|
|`EpicGames_PlayerDataStorage_FileHeaderHasNewerVersion`|User is trying to read file that has header from newer version of SDK. Game/SDK needs to be updated.|
|`EpicGames_PlayerDataStorage_FileCorrupted`|The file is corrupted. In some cases retry can fix the issue.|
|`EpicGames_Connect_ExternalTokenValidationFailed`|EOS Auth service deemed the external token invalid|
|`EpicGames_Connect_UserAlreadyExists`|EOS Auth user already exists|
|`EpicGames_Connect_AuthExpired`|EOS Auth expired|
|`EpicGames_Connect_InvalidToken`|EOS Auth invalid token|
|`EpicGames_Connect_UnsupportedTokenType`|EOS Auth doesn't support this token type|
|`EpicGames_Connect_LinkAccountFailed`|EOS Auth Account link failure|
|`EpicGames_Connect_ExternalServiceUnavailable`|EOS Auth External service for validation was unavailable|
|`EpicGames_Connect_ExternalServiceConfigurationFailure`|EOS Auth External Service configuration failure with Dev Portal|
|`EpicGames_Connect_LinkAccountFailedMissingNintendoIdAccount_DEPRECATED`|EOS Auth Account link failure. Tried to link Nintendo Network Service Account without first linking Nintendo Account. DEPRECATED: The requirement has been removed and this error is no longer used.|
|`EpicGames_UI_SocialOverlayLoadError`|The social overlay page failed to load|
|`EpicGames_Lobby_NotOwner`|Client has no permissions to modify this lobby|
|`EpicGames_Lobby_InvalidLock`|Lobby lock required for operation|
|`EpicGames_Lobby_LobbyAlreadyExists`|Lobby already exists in the system|
|`EpicGames_Lobby_SessionInProgress`|Lobby is already in progress|
|`EpicGames_Lobby_TooManyPlayers`|Too many players to register with this lobby|
|`EpicGames_Lobby_NoPermission`|Client has no permissions to access this lobby|
|`EpicGames_Lobby_InvalidSession`|Invalid lobby session reference|
|`EpicGames_Lobby_SandboxNotAllowed`|Sandbox ID associated with auth didn't match|
|`EpicGames_Lobby_InviteFailed`|Invite failed to send|
|`EpicGames_Lobby_InviteNotFound`|Invite was not found with the service|
|`EpicGames_Lobby_UpsertNotAllowed`|This client may not modify the lobby|
|`EpicGames_Lobby_AggregationFailed`|Backend nodes unavailable to process request|
|`EpicGames_Lobby_HostAtCapacity`|Individual backend node is as capacity|
|`EpicGames_Lobby_SandboxAtCapacity`|Sandbox on node is at capacity|
|`EpicGames_Lobby_TooManyInvites`|User has received too many invites|
|`EpicGames_Lobby_DeploymentAtCapacity`|Deployment on node is at capacity|
|`EpicGames_Lobby_NotAllowed`|Lobby operation not allowed|
|`EpicGames_Lobby_MemberUpdateOnly`|While restoring a lost connection lobby ownership changed and only local member data was updated|
|`EpicGames_Lobby_PresenceLobbyExists`|Presence lobby already exists for the client|
|`EpicGames_TitleStorage_UserErrorFromDataCallback`|User callback that receives data from storage returned error.|
|`EpicGames_TitleStorage_EncryptionKeyNotSet`|User forgot to set Encryption key during platform init. Title Storage can't work without it.|
|`EpicGames_TitleStorage_FileCorrupted`|Downloaded file is corrupted.|
|`EpicGames_TitleStorage_FileHeaderHasNewerVersion`|Downloaded file's format is newer than client SDK version.|
|`EpicGames_Mods_ModSdkProcessIsAlreadyRunning`|ModSdk process is already running. This error comes from the EOSSDK.|
|`EpicGames_Mods_ModSdkCommandIsEmpty`|ModSdk command is empty. Either the ModSdk configuration file is missing or the manifest location is empty.|
|`EpicGames_Mods_ModSdkProcessCreationFailed`|Creation of the ModSdk process failed. This error comes from the SDK.|
|`EpicGames_Mods_CriticalError`|A critical error occurred in the external ModSdk process that we were unable to resolve.|
|`EpicGames_Mods_ToolInternalError`|A internal error occurred in the external ModSdk process that we were unable to resolve.|
|`EpicGames_Mods_IPCFailure`|A IPC failure occurred in the external ModSdk process.|
|`EpicGames_Mods_InvalidIPCResponse`|A invalid IPC response received in the external ModSdk process.|
|`EpicGames_Mods_URILaunchFailure`|A URI Launch failure occurred in the external ModSdk process.|
|`EpicGames_Mods_ModIsNotInstalled`|Attempting to perform an action with a mod that is not installed. This error comes from the external ModSdk process.|
|`EpicGames_Mods_UserDoesNotOwnTheGame`|Attempting to perform an action on a game that the user doesn't own. This error comes from the external ModSdk process.|
|`EpicGames_Mods_OfferRequestByIdInvalidResult`|Invalid result of the request to get the offer for the mod. This error comes from the external ModSdk process.|
|`EpicGames_Mods_CouldNotFindOffer`|Could not find the offer for the mod. This error comes from the external ModSdk process.|
|`EpicGames_Mods_OfferRequestByIdFailure`|Request to get the offer for the mod failed. This error comes from the external ModSdk process.|
|`EpicGames_Mods_PurchaseFailure`|Request to purchase the mod failed. This error comes from the external ModSdk process.|
|`EpicGames_Mods_InvalidGameInstallInfo`|Attempting to perform an action on a game that is not installed or is partially installed. This error comes from the external ModSdk process.|
|`EpicGames_Mods_CannotGetManifestLocation`|Failed to get manifest location. Either the ModSdk configuration file is missing or the manifest location is empty|
|`EpicGames_Mods_UnsupportedOS`|Attempting to perform an action with a mod that does not support the current operating system.|
|`EpicGames_AntiCheat_ClientProtectionNotAvailable`|The anti-cheat client protection is not available. Check that the game was started using the anti-cheat bootstrapper.|
|`EpicGames_AntiCheat_InvalidMode`|The current anti-cheat mode is incorrect for using this API|
|`EpicGames_AntiCheat_ClientProductIdMismatch`|The ProductId provided to the anti-cheat client helper executable does not match what was used to initialize the EOS SDK|
|`EpicGames_AntiCheat_ClientSandboxIdMismatch`|The SandboxId provided to the anti-cheat client helper executable does not match what was used to initialize the EOS SDK|
|`EpicGames_AntiCheat_ProtectMessageSessionKeyRequired`|(ProtectMessage/UnprotectMessage) No session key is available, but it is required to complete this operation|
|`EpicGames_AntiCheat_ProtectMessageValidationFailed`|(ProtectMessage/UnprotectMessage) Message integrity is invalid|
|`EpicGames_AntiCheat_ProtectMessageInitializationFailed`|(ProtectMessage/UnprotectMessage) Initialization failed|
|`EpicGames_AntiCheat_PeerAlreadyRegistered`|(RegisterPeer) Peer is already registered|
|`EpicGames_AntiCheat_PeerNotFound`|(UnregisterPeer) Peer does not exist|
|`EpicGames_AntiCheat_PeerNotProtected`|(ReceiveMessageFromPeer) Invalid call: Peer is not protected|
|`EpicGames_AntiCheat_ClientDeploymentIdMismatch`|The DeploymentId provided to the anti-cheat client helper executable does not match what was used to initialize the EOS SDK|
|`EpicGames_AntiCheat_DeviceIdAuthIsNotSupported`|EOS Connect DeviceID auth method is not supported for anti-cheat|
|`EpicGames_RTC_TooManyParticipants`|EOS RTC room cannot accept more participants|
|`EpicGames_RTC_RoomAlreadyExists`|EOS RTC room already exists|
|`EpicGames_RTC_UserKicked`|The user kicked out from the room|
|`EpicGames_RTC_UserBanned`|The user is banned|
|`EpicGames_RTC_RoomWasLeft`|EOS RTC room was left successfully|
|`EpicGames_RTC_ReconnectionTimegateExpired`|Connection dropped due to long timeout|
|`EpicGames_ProgressionSnapshot_SnapshotIdUnavailable`|The number of available Snapshot IDs have all been exhausted.|
|`EpicGames_KWS_ParentEmailMissing`|The KWS user does not have a parental email associated with the account. The parent account was unlinked or deleted|
|`EpicGames_KWS_UserGraduated`|The KWS user is no longer a minor and trying to update the parent email|
|`EpicGames_Android_JavaVMNotStored`|EOS Android VM not stored|

  <br>


<br><br>

---