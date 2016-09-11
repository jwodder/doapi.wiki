Known Errors in the API Documentation
=====================================

- The docs state that paginated results are 25 per page by default; it is
  actually 20 per page.
- Descriptions for accounts are missing.
- The examples for "List all Droplet Neighbors" show the API returning an array
  of objects instead of just an object.
- The documentation claims that the API accepts HEAD requests, but actually
  making such requests seems to always result in a 404.
- The `locked` field of floating IP objects is not documented (though it does
  appear in the examples).
- The `region` field of action objects is stated to be a nullable string, but
  it is actually an object.
- Despite what the written documentation (but not the curl example) may imply,
  the body of a tag/untag request must be a dictionary with a `"resources"`
  field containing an array of dicts, not a top-level array.
- When creating a droplet, the parameter for specifying volumes to attach is
  named `"volumes"`, not `"volume"`.

Unanswered Questions About the API
==================================

- Can a droplet or image have more than one in-progress action on it at a time?
    - The docs say "If a Droplet action is uncompleted it **may** block the
      creation of a subsequent action for that Droplet" (emphasis added).
- Is fetching an action via `/v2/actions/$ACTION_ID` always equivalent to
  fetching via `/v2/$RESOURCE_TYPE/$RESOURCE_ID/actions/$ACTION_ID`?
- Is there any guarantee about the order actions (or anything else, really) are
  returned in when fetching more than one?  They appear to be returned in
  reverse chronological order.
- Can a non-error response object ever contain keys other than
  `droplet`/`action`/etc., `links`, and `meta`?
- Can an image slug take the place of an image ID in all URLs that use the
  latter, or is this only allowed when retrieving a single image?
- What are all of the `resource_type`s that action objects can be associated
  with?
- When creating a domain record, can non-required attributes for the record
  type be omitted?  Can non-required attributes always be present anyway, and
  if so, must they then be null?
- Exactly which droplet actions can only be carried out when the droplet is
  already off?
- What happens if two droplets both named `foo.managed.domain` are created?
- How are error responses structured?
- Can floating IPs be IPv6?  If so, how are they converted to `resource_id`s of
  actions?
- When fetching images, will specifying both a type and `private=true` ever
  return a nonempty list?
- It appears that listing a floating IP's actions can also return actions from
  when you previously owned the same IP, even if the address has been destroyed
  & recreated in the interim.  Look into this.  (Or maybe they fixed it?)
- Can a droplet, image, or SSH key have an integer string as its name?
- Can an SSH key have a fingerprint as its name?
- What happens if you act on a group of droplets by tag when some but not all
  of them can have the given action performed on them at that time?

Other Notes
===========
- When results are paginated, any URL query string parameters that were set in
  the initial request (except "page", of course) will be present in all of the
  link URLs, even meaningless parameters added by the user.
- There appear to be no constraints on having two or more droplets, images, or
  SSH keys with the same name.

Droplets
--------
- The follow droplet actions can only be performed when the droplet is already
  on:
    - `power_off`
    - ???

- The follow droplet actions can only be performed when the droplet is already
  off:
    - `snapshot`
    - `rebuild`
    - `power_on`
    - `resize` (according to documentation)
    - ???

    These actions all seem to turn the droplet on after completing; look into.

- The `enable_ipv6` action does not require the droplet to be off, and it does
  not turn the droplet off.
- It appears that a droplet is "locked" iff there is currently an action in
  progress on it.
- Droplet names can only contain alphanumeric characters, `.`, and `-`.
- `next_backup_window` objects apparently consist of just `"start"` and `"end"`
  fields containing timestamps.
- The feature for creating multiple droplets at once won't let you create more
  than ten droplets at a time.
- Reboot and shutdown actions initiated via the command line rather than the
  API do not show up in a droplet's action history in the API.
- The elements of the `tags` field of a droplet object are strings.
- It seems that the status of a `shutdown` action only indicates whether the
  `shutdown` program has been invoked; the program can then go on to fail, and
  the `shutdown` action will remain `completed`.
- It is possible for there to exist two kernels (for the same droplet) with the
  same name & version but different IDs.
- It is possible for a kernel's version to be `null`.
- The API previously had [a feature for "upgrading"
  droplets](https://www.digitalocean.com/community/tutorials/how-to-manually-initiate-droplet-upgrade-to-latest-digitalocean-cloud),
  but this has since been
  [removed](https://www.digitalocean.com/community/questions/upgrade-droplet-api-action-gone).
- It is possible for a `power_cycle` command to be issued from the affected
  droplet and for the API to respond before the power cycle begins.
- Deleted snapshots can still be listed in a droplet's `snapshot_ids` for a
  period of time.  (This might be a bug.)
- Unknown parameters in a droplet creation action will be silently ignored.
- The `"volumes"` parameter is ignored when creating multiple droplets at once
  (even if you're only creating a single droplet!).

Images
------
- Snapshots are allowed to have the same name as an image slug.
- There can be public images with `null` slugs (or even no slugs?)
- A newly-created snapshot image will not have any actions in its history.
- There are no restrictions against naming a snapshot something like
  "`@#$%^&*`."
- Requests to `/v2/images?private=false` will ignore the `private` parameter
  and return all images
- Private images do not have "locked" attributes
- It's possible for the `size_gigabytes` field of an image to be `null`.

Floating IPs
------------
- An action associated with a floating IP has a `resource_type` of
  `"floating_ip"` and a `resource_id` equal to the IP address interpreted as
  bytes of a big-endian integer.
- Actions to assign & unassign floating IPs are only associated with the IPs,
  not the droplets.
- Floating IPs assigned to a droplet do not show up in the droplet's `networks`
  field.
- A floating IP cannot be assigned to a droplet that already has another
  floating IP assigned to it.  Attempting to do this as part of floating IP
  creation will cause the creation action to succeed but the assigment action
  to fail.
- Destroying a droplet with an assigned floating IP causes the IP to become
  unassigned but still remain.

Actions
-------
- Responses to actions now include an undocumented `.links.actions` field
  containing an array of objects with `"href"` (action endpoint), `"id"`
  (action ID), and `"rel"` (description of the action) fields.
- Records of old actions are retained even when the resources they operated on
  are deleted.
- The `region` and `region_slug` fields of an action may be `null`, such as for
  image deletion actions.

SSH Keys
--------
- Creating an SSH key with an empty `"name"` field will result in the new key
  resource using the key's comment field as its name.  If the comment field is
  empty or absent, an abbreviated form of the actual body of the public key
  will be used for the name instead.
- If one attempts to register an SSH key that actually consists of multiple
  (newline-separated) public keys, it appears that DigitalOcean will treat all
  of the keys after the first as part of the first key's comment.

Domains & Domain Records
------------------------
- If you attempt to create a domain record with a non-integral value for port,
  priority, and/or weight that nevertheless falls within the allowed integer
  range, the value will be rounded down to the nearest integer.

Tags
----
- Applying a tag to a resource that already has that tag does nothing.
- Trying to add a nonexistent tag to a resource gives you a 404; the tag will
  not be created for you.
- A request to `/v2/droplets?tag_name=nonexistent_tag` simply returns an empty
  list rather than 404'ing.

Volumes
-------
- Two different volumes are allowed to have the same name as long as they are
  in different regions.
- Retrieving volumes by just name or region (i.e., `GET /v2/volumes?name=NAME`
  or `GET /v2/volumes?region=REGION`) is allowed, though not explicitly
  documented.
- Specifying the region is unnecessary when attaching or detaching a volume by
  name.  (Specifying just the region without the volume name is not allowed,
  though.)
- Omitting either the volume name or region when deleting or resizing volumes
  by name is not allowed.
- There are no actions for creating or destroying volumes.
- Only attach & detach actions seem to be listed under
  `/v2/volumes/$ID/actions`, not resize actions.
- Actions on volumes have `"resource_type": "backend"` and `"resource_id":
  null`.
- Volume resize actions have null `region` and `region_slug` fields.
- Passing a `"region"` field to a volume action when the volume ID is already
  specified in the URL is unnecessary (though, if a region is supplied, it must
  be correct).
- Actions to attach & detach volumes are only associated with the volumes, not
  the droplets.
- Attaching a volume to a droplet as part of creating the droplet does not seem
  to be recorded as an action.
- Although not documented, it is possible to resize a volume by name.

Observed Error Responses
------------------------
The body of an error response is a JSON object with two fields: `"id"`,
containing a string naming the associated HTTP status code, and `"message"`,
containing a human-readable message.  Some errors also come with a
`"request_id"` field containing a UUID.

Cause | HTTP Status | `id` | `message`
----- | ----------- | ---- | ---------
Registering an SSH public key that is already registered to your account | 422 | `"unprocessable_entity"` | `"SSH Key is already in use on your account"`
Fetching a droplet that does not exist or that belongs to another account | 404 | `"not_found"` | `"The resource you were accessing could not be found."`
Creating a droplet with an invalid name | 422 | `"unprocessable_entity"` | `"Name Only valid hostname characters are allowed. (a-z, A-Z, 0-9, . and -)"`
Registering an invalid SSH public key | 422 | `"unprocessable_entity"` | `"Key invalid type, we support 'ssh-rsa', 'ssh-dss', 'ecdsa-sha2-nistp256', 'ecdsa-sha2-nistp384', or 'ecdsa-sha2-nistp521'"`
Assigning a floating IP to a droplet in another region | 422 | `"unprocessable_entity"` | `"IPs can only be assigned to Droplets in the same region."`
Allocating a new floating IP when you've already reached the maximum amount (3 for normal accounts) | 422 | `"unprocessable_entity"` | `"Reserving this IP will exceed your Floating IP limit"`
Creating a DNS record with an invalid value | 422 | `"unprocessable_entity"` | `"Data needs to end with a dot (.)"`
Creating a DNS record with an invalid record type | 422 | `"unprocessable_entity"` | `"Record type is not included in the list"`
Creating a non-CNAME DNS record with a name already used for a CNAME record | 422 | `"unprocessable_entity"` | `"records cannot share a name with a CNAME record"`
Creating a CNAME record with a name already used for another record | 422 | `"unprocessable_entity"` | `"CNAME records cannot share a name with other records"`
Creating more than ten droplets in a single request | 422 | `"unprocessable_entity"` | `"You cannot create more than 10 droplets at a time"`
Performing an action on an active droplet that requires the droplet to be off | 422 | `"unprocessable_entity"` | `"Droplet is currently on. Please power it off to run this event."`
Upgrading a droplet (as of 2016-01-02) | 410 | `"deprecated"` | `"The specified action type is no longer available."`
Requesting an invalid URL | 404 | `"not_found"` | `"The resource you were accessing could not be found."`
POSTing invalid JSON | 400 | `"bad_request"` | `"Your request body was malformed."`
Creating a SRV record with an invalid name | 422 | `"unprocessable_entity"` | `"record name is invalid: must be in the format of _service._protocol.domain.com"`
Creating a domain record with an invalid priority | 422 | `"unprocessable_entity"` | `"Priority Priority must be an integer between 0 and 65535"`
Creating a domain record with an invalid port | 422 | `"unprocessable_entity"` | `"Port Port must be an integer between 1 and 65535"`
Creating a domain record with an invalid weight | 422 | `"unprocessable_entity"` | `"Weight Weight must be an integer between 0 and 65535"`
Deleting a DO-supplied public image | 403 | `"forbidden"` | `"You do not have permissions to perform this action."`
Performing an API request when your rate limit is exhausted | 429 | `"too_many_requests"` | `"API Rate limit exceeded."` <!-- taken from documentation -->
Omitting a required field from a POST body | 400 | `"parameter_missing"` | `"param is missing or the value is empty: $MISSING_FIELD"`
Using an invalid API token | 401 | `"unauthorized"` | `"Unable to authenticate you."`
Internal server error | 500 | `"api_error"` | `"Looks like something went wrong. If this continues, please open a support ticket so we can help you out. "`
Assigning a floating IP to a locked(?) droplet | 422 | `"unprocessable_entity"` | `"Droplet already has a pending event."`
Resizing a droplet to a smaller size | 422 | `"unprocessable_entity"` | `"Size can not be smaller than the Droplet's original size"`
Creating a tag with an invalid name | 422 | `"unprocessable_entity"` | `"Name only allows alphanumerice characters, dashes, underscores, and colons"`
Creating a volume with a name that already exists in the given region | 409 | `"already_exists"` | `"already exists"`
Attempting any volume-related operation (even `GET /v2/volumes?region=REGION`) on a region that doesn't support volumes | 422 | `"unprocessable_entity"` | `"Storage is not supported for this region"`
Attempting to resize a volume to a lesser or equal size | 422 | `"unprocessable_entity"` | `"can only increase size"`

<!--
Other errors to get the messages for:
 * Creating a droplet when you've reached your limit (message: "You have reached your droplet limit.")
 * Creating enough droplets at once to exceed your limit?
 * Creating a droplet (or doing anything?) when you haven't paid your bills (I saw that once)
 * Restoring a droplet to an image that isn't one of its backups
 * Unassigning an already-unassigned floating IP
 * Registering a domain name that is already in DO's system
 * Assigning a floating IP to a droplet that already has one?
 * Attaching a volume to a droplet in a different region
 * Attaching a volume to more than one droplet
 * Attaching more than five volumes to a single droplet
 * Attaching a volume to a droplet it's already attached to
 * Detaching a volume from a droplet it's not attached to
-->

<!-- vim:set nowrap: -->
