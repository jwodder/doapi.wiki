# Features for Future Releases

- Make the code work in both Python 2 and Python 3
- Add the ability to wait for a floating IP to become locked/unlocked?
- Support `HEAD` requests?
- Allow sending request bodies when paginating?
- I think Python 2.6 (and 3.0 <= Python < 3.2?) can be supported by adding:

        extras_require={':python_version=="2.6"': ['argparse']}

    to `setup.py`; look into this.  (See PEP 496? PEP 508?)  (Note that support
    for pre-2.6 Python is not a good idea, as it lacks the `except FooError as
    e` syntax and the `str.format` method, among other things.)

    - cf. <http://stackoverflow.com/q/21082091/744178>
    - Problem: `importlib` doesn't exist in 2.6 and 3.0 (use `imp` instead?)

## Command-Line Interface

- Improved error handling
    - When creating/operating on multiple objects and one produces an error,
      there should be an option for continuing with the rest (including
      waiting?)
    - Add an option to cause error results to be returned alongside non-errors
      in output lists?
    - Always output descriptive error messages when the user tries to operate
      on an object that doesn't exist

- Droplet action commands that require the droplet to be off should have a flag
  for ensuring it's off beforehand

- Add `--all` options for everything that takes a list of objects to operate
  on? (except the "delete" commands; that'd be bad)
    - At the very least, this should be done for all of the commands that
      simply fetch data without changing anything.
    - Instead of having an `--all` option, just fetch everything when no
      objects are specified?

- Running just `doapi-TYPE` (or `doapi TYPE`) should be equivalent to
  `doapi-TYPE show`.

- `doapi-droplet new`: Add an option for not creating a droplet if the name is
  already in use but instead returning the pre-existing droplet
    - Only do this when there's only one pre-existing object (erroring
      otherwise) ?

- `doapi-droplet`: Add synonyms for some actions:
    - `on` = `power-on`
    - `off` = `power-off`
    - `backups-on` = `enable-backups`
    - `backups-off` = `disable-backups`
    - `set-kernel` = `change-kernel`
    - `rekernel` = `change-kernel` ?
    - `chkernel` = `change-kernel` ?
    - `show-backups` = `backups` (for symmetry with `show-snapshots`)
    - `show-kernels` = `kernels` ?
    - `6on` = `enable-ipv6`?
    - [SOMETHING shorter than "enable-private-networking"; `private-on`?]
    - [others?]

- `doapi-<ssh-key/image>`: Allow `rename` as a synonym of `update`?
- `doapi-droplet`: Allow `update` as a synonym of `rename`?

- Prevent creation of objects whose name could be confused with an ID,
  fingerprint (for SSH keys), or slug (for images) unless some option
  (`--force`?) is given

- `doapi-ssh-key`:
    - Add an option for only creating if there isn't already a key with the
      same fingerprint (and another for returning the pre-existing key in that
      case?)
        - Do the same thing for key names?
    - Add an option for passing the entire key as a string?
    - Add a way to fetch keys with the same fingerprint as a key in a given
      file
    - Add a way to create an SSH key without specifying a name?

- All operations should be doable in batches via an option (mutually exclusive
  with positional arguments) for reading a JSON list of objects (specifying
  what to operate on and any arguments; instead of an object, one can use a
  string or int, which is treated like an object ID given on the command line)
  from a file.
    - Also give plain `doapi` a batch mode for executing arbitrary actions on
      arbitrary objects
    - better idea: Instead of giving every command & subcommand a batch option,
      add a `doapi-batch` command for performing batch operations
    - cf. the draft `--json <file>` option to `doapi-droplet new`:

        > A JSON array (or an object, which is treated as an array of one) is
        > read from <file> (which may be '-'), the -i/-s/-r values are applied
        > to those objects that are missing them, and the droplets are created
        > from the objects.  When --json is given, no `name` arguments should
        > be given.

- Implement config files for specifying default values for:
    - API token
    - file containing API token
    - timeout
    - endpoint
    - wait time
    - wait interval
    - whether to wait/what operations to wait on?
    - whether & when to enforce name uniqueness among droplets, SSH keys, &
      images (including erroring out when asked to fetch or operate on a
      non-unique name versus fetching/operating on all objects with that name)
        - This will necessitate also adding (or overloading?) command-line
          options for overriding the config file's uniqueness policies and
          setting the policies back to their defaults.
            - Make `--unique` also set fetch & operate commands back to
              erroring on duplicate names
            - Make `--multiple`(?) also set creation commands back to allowing
              non-unique names
    - default parameters to pass when creating a droplet
    - whether to allow misleading-looking names for objects

    Should the config files be in JSON or INI format?

- For `doapi-<droplet/image>`, allow the user to specify individual actions of
  an object by writing `object@num`, where `num` is `0` (`1`?) for the most
  recent action, `1` (`-1`? `2`?) for the action before that, etc.

- For `doapi-droplet restore`, allow the user to specify a backup by how many
  backups back to go; e.g., `@0` (`@1`?) is the most recent backup, `@1` is the
  one before that, etc.

- Let the user specify an unknown status to `doapi-droplet wait` if the
  `--force`(?) option is used

- Give `doapi-region` and `doapi-size` "`show`" commands for fetching only
  specific regions/sizes

- Give commands that fetch/operate on multiple objects `--ignore` options for
  skipping objects that don't exist?
    - Only support this option when `--multiple` is also supplied?

- Give `delete` commands (and others?) a `--force` option for deleting as much
  as possible even if some of the given objects don't exist

- Give all commands that either have `--wait` (except 'new') or are 'wait' an
  option for dumping the manipulated objects instead of the completed actions
    - Because fetching objects while an action is still in progress on them
      doesn't seem that useful/meaningful, this will only be available to
      "waiters" and will imply `--wait`.

- Give `doapi-<droplet/image/floating-ip> delete` waiting options for waiting
  on each object's "destroy" action

- Add a single-character abbreviation for `--api-token-file`
- Eliminate `--api-token-file` by changing `--api-token`'s argument to
  `token|@file`?

- `doapi-droplet`: Give `shutdown`, `power-off`, and `power-on` options to make
  them skip over any droplets that are already off/on (or should that be the
  default behavior?)
    - Add similar idempotency for `enable-backups`, `disable-backups`,
      `enable-ipv6`, and `enable-private-networking`?

- Give `doapi-domain` commands for only showing records with a given type or
  name?

- Add a way to force `-K` arguments to `doapi-droplet new` to always be
  interpreted as filenames

- Add an option (`--quiet`?) to disable warnings about creating objects with
  names that are already taken

- Make `doapi-droplet new --ssh-key` accept files containing more than one key
    - Do the same for `doapi-ssh-key new`?

- Give `doapi-request` an `-o`/`--output` option?

- Support referring to a snapshot named "snap" of a(n extant) droplet named
  "drop" in the format "`drop/snap`" (and similarly for backup images?)

- Give `doapi-request` an option for outputting the response body verbatim
  instead of trying to parse & prettify it

- Allow specifying `--params` dicts as (comma-separated?) sequences of
  `key=value` pairs
    - Alternatively, allow specifying params via multiple `-P key=value`
      arguments

- When waiting for an action to complete, exit with a nonzero status if the
  action errors out (or times out?)

- Give `show` etc. commands options for tabular output with prettytable?

- Make `doapi-droplet tag` automatically create the tag if it doesn't already
  exist?

- Add confirmation prompts when deleting objects

### Internals

- When not all objects of a type have been cached, labels that are valid IDs
  (or fingerprints or potential slugs) should not cause everything to be
  fetched (but the result should still be cached)

- Store lists of images, regions, sizes, & accounts (and other objects?) in a
  local cache that is automatically updated whenever it gets too old (24
  hours?)

## Library

- Should slugs be allowed as alternative identifiers for images the same way
  fingerprints are for SSH keys?  (This depends on the circumstances under
  which the API will allow a slug in place of an ID in the first place.)
- Give `fetch_<specific object>` methods an argument to make them return `None`
  when the object doesn't exist/returns a 404 instead of erroring?
    - Could this be done with a decorator?
- Add a method for testing whether a given SSH key is already registered or not
- Add methods for getting the number of droplets/images/etc. by making one
  request and checking the "meta" field rather than fetching & counting
  everything
    - Would it be possible to instead make `paginate` add a "`total`" attribute
      to the generators?
    - Give the `show` commands a `--qty` option for outputting just this number
- Give `doapi` a method for fetching a domain record from a given domain
  without first fetching the domain object?
- Add the SSH key autoregistration feature directly to `create_droplet`?
- Give the library the same lookup-by-name functionality as the CLI?
- Give the user a way to pass arbitrary extra arguments to `requests`
- Handle responses containing non-JSON data
- Distinguish responses that are just `null` from empty responses?
- Support passing arbitrary extra arguments to all POST calls?
- Support passing arbitrary extra arguments to `fetch_all_images`?
- Support passing arbitrary extra arguments to all `fetch_all_*` methods?
- Convert RateLimit-Reset to a `datetime`?
- Let the `image` argument to `Droplet.rebuild` default to the droplet's
  current image?

### Actions & Waiting

- Give `Droplet` one or more methods that combine a "power off/on" action with
  a regular droplet action so that the user can execute the latter action
  properly without too much code
    - Doing this on multiple droplets in parallel _must_ be supported
- Once I'm sure `doapi-action`'s `all_in_progress` works correctly, make it a
  method of `doapi` (`fetch_in_progress_actions`?)
- Raise an exception if an Action errors out while waiting for it to complete?
- Add methods for waiting for a droplet (or image or floating IP?) to finish
  being deleted
- idea: Add a "Waitable" ("Awaitable"?) ABC for Actions, statuses of objects,
  groups thereof, and eventually multi-stage operations with the following
  methods:
    - `poll()` — check whether what we're waiting for has happened; returns
      `True` if it has or `False` if we're still waiting and raises an
      exception if the event failed
    - `wait` — calls `poll` until something happens
    - `raise_for_error`?
    - `status` (property) ?
    - `object`(?) (property) — the underlying object (Action, Droplet, etc.)
      being waited on

    Note that Droplets will not implement this ABC; instead, the act of waiting
    for a droplet's status to be a certain value will be its own Waitable
    class.

### Functionality that does not directly involve API calls

- Fix `Resource.__repr__`'s handling of meta attributes
    - Show `doapi_manager` and DomainRecord's `domain`
        - Should `doapi_manager` be omitted from nested objects?
    - Do not show `_meta_attrs` (which isn't supposed to be in `vars()` anyway)
      or NetworkInterface's `ip_version`
    - Show `fields` as a dict with all nested objects converted to dicts?
- Add a public function/static method for getting the user's API token using
  the same rules as the command-line programs
- Give `Networks` an `__iter__` method?
- Add a public utility function (`SSHKey.find_fingerprint`?) for computing SSH
  public key fingerprints?
    - Support public keys with "options" fields?
- Add debug logging
    - Add a universal command-line option for controlling logging
- Make `doapi` into a context manager that calls `close()` on exit?
- Add a way to update a resource object in place after calling one of its
  mutating methods?
- Give `Image` and `Volume` a `region_slug` property?

### Internals

- Add a "Fetchable" ABC that defines the abstract property `_url` (API path
  without the endpoint), concrete property `url`, and concrete method `fetch`?
- Make `DomainRecord` more robust with regards to potentially lacking a
  `doapi_manager` and/or `domain` object or having a string for a `domain`
  object
- Give `_wait` an argument for sleeping before the first fetch, for use by
  methods that pass just-fetched objects to it
- Make all exceptions inherit from a common do-nothing class? (named
  `DOAPIError`?  Then what will `DOAPIError` have to be renamed to?)
