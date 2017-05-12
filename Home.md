PANOSApiClient() is the base class that must be declared with an IP address as well as either an API key or username/password combination. If username/password combination is supplied, then a key generation will be performed upon initialization.

API calls are made against the APICall() subclass method. The configuration for calls are stored in apicalls.json. Each configured API call has four possible arguments:
* type (required): command type
* rargs (required for some): required arguments that must be supplied upon call as defined by list from apicalls.json
* oargs (optional for some)