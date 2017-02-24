# Blueprint for Atmosphere script, "application_to_provider.py"

Would live in atmosphere/scripts/

Makes an application available on a new provider.
Handles population of image data and metadata.
Takes an application ID and a provider ID as input.

## Procedure
For each ApplicationVersion of the specified application:
- Copy the Glance image to new provider (see below)
- Create a ProviderMachine and an InstanceSource for that ApplicationVersion, populating InstanceSource with

### Image copy process
- Get image from existing cloud
  - Get metadata (all properties, container_format, disk_format, is_public, name, owner?)
  - Get location
- Put image on new cloud
  - Create new image
  - Set metadata (all properties, container_format, disk_format, is_public, name, owner?)
- Transfer image to new storage location
  - In the case of iRODS:
    - Derive path from glance location
    - `icp` to new
    - Set location for image in glance
  - Otherwise:
    - Download image from existing provider
    - Upload image to new provider

## Questions
- Does image owner (in glance) matter? Do we care if it is 'atmoadmin' in all cases?
- Is "fast iRODS transfer via `icp`" more complexity than it's worth, when we know glance client will let us download/upload image regardless of backend?