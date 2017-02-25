# Blueprint for Atmosphere(2) script, "application_to_provider.py"

Use case: Adding a provider to Atmosphere(1) deployment, need to make applications available on the new provider.

This script will accomplish that. Handles population of image data and metadata. Takes an application ID and a provider ID as input.

## Procedure
For each ApplicationVersion of the specified application:
- Copy the Glance image to new provider (see Image copy process below)
- Create a ProviderMachine and an InstanceSource for that ApplicationVersion, populating InstanceSource.identifier with the Glance image ID

### Image copy process
- Get image from existing cloud
  - Get metadata (all properties, container_format, disk_format, is_public, name, owner?)
  - Get location
- Put image on new cloud
  - Create new image
  - Set metadata (all properties, container_format, disk_format, is_public, name, owner?)
- Transfer image to new storage location
  - Option 1 using glance client:
    - (simple way that doesn't violate abstractions but xfers more data)
    - Download image from existing provider
    - Upload image to new provider
  - Option 2 using Python iRODS client:
    - (Requires Atmosphere(1) to know about how images are stored in iRODS, but will be faster)
    - Derive iRODS path from glance location
    - `icp` file to iRODS collection for new provider
    - Set `irods://` URI location for image in glance

## Questions
- Does image owner (in glance) matter? Do we care if it is 'atmoadmin' in all cases?
- Which image metadata does and doesn't matter to Atmosphere(2)?
- How are tags handled, why are tags in Atmosphere(2) sometimes different than tags stored in Glance metadata?