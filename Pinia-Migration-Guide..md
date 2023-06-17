# Structure

Structures in Pinia have been flattened considerably, they no longer follow a module format.

This means the following:
1. We can flatten out our stores to a single file.
2. The store is automatically typed and requires no interfaces.
3. Within the setup methodology the concept of getters, mutations and actions has become blurred.

In the interest of shared terminology we'll continue using the terminology.

## How to combine
mutations are often written as setter functions to assist in wrapping some common mutation logic. Any name conflicts with actions, the action should retain the name and the setter should be updated. This is will reduce the complexity in updating the component logic and most of the store is consumed in the form of getters and actions and not direct calls to mutations.

// more to come.

## Examples
The following structure has been followed:

```TypeScript
// Injected services and utils
const logger = container.get<ILogger>(SERVICE_IDENTIFIER.Logger);
const patientService = container.get<IPatientService>(SERVICE_IDENTIFIER.PatientService);

// other stores
const errorStore = useErrorStore();

// ref variables
const user = ref(new User());
const oidcUserInfo = ref<OidcUserInfo>();

// computed variables
const userIsRegistered = computed(() => {
        return user.value === undefined
            ? false
            : user.value.acceptedTermsOfService;
    });

// getter functions (example from comments.ts)
function entryHasComments(entryId: string): boolean {
        return comments.value[entryId] !== undefined;
    }

// mutation setters
function setOidcUserInfo(userInfo: OidcUserInfo) {
        user.value.hdid = userInfo.hdid;
        oidcUserInfo.value = userInfo;
        setLoadedStatus();
    }

// internal helper functions (to be used by actions normally)
function handleError(
        resultError: ResultError,
        errorType: ErrorType,
        errorSource: ErrorSourceType
    ) {
        logger.error(`Error: ${JSON.stringify(resultError)}`);
        setUserError(resultError.resultMessage);
        // ... ommited for brevity
     }

// Action functions - return promises directly from services and do not wrap in new Promise(() => {}) structure.
function createProfile(request: CreateUserRequest): Promise<void> {
        return userProfileService
            .createProfile(request)
            .then((userProfile) => {
                logger.verbose(`User Profile: ${JSON.stringify(userProfile)}`);
                setProfileUserData(userProfile);
            })
            .catch((resultError: ResultError) => {
                handleError(
                    resultError,
                    ErrorType.Create,
                    ErrorSourceType.Profile
                );
                throw resultError;
            });
    }

// return all variables and methods to be exposed to components for use (comments are unnecesary and are only for indication)
return {
// ref and computed variables
        user,
        lastLoginDateTime,
        oidcUserInfo,
        isValidIdentityProvider,
        userIsRegistered,
        userIsActive,
        hasTermsOfServiceUpdated,
        smsResendDateTime,
        quickLinks,
        patient,
        patientRetrievalFailed,
        isLoading,
// actions and mutations required directly by components
        createProfile,
        retrieveProfile,
        updateUserEmail,
        updateSMSResendDateTime,
        setUserPreference,
        updateQuickLinks,
        validateEmail,
        closeUserAccount,
        recoverUserAccount,
        retrieveEssentialData,
        updateAcceptedTerms,
        clearUserData,
        setOidcUserInfo,
    };
```

# Implementation

To come.
