# Common
The anonymous user stands for the page views coming from unrecognized user.

The signed-in user stands for the users who have logged in successfully and with relevant role assigned.

## Roles
There are two roles defined
- Gallery Admin.
- Gallery Pro.

## Claims
TBD.

## Protected album with Access Code
It is quite a common case to share photo with you specified users only. In this case, asked all your clients to register their ID won't be a polite manner, therefore, using an access code is an ideal solution.

You can change the access code to invalid the sharing.

## Performance
TBD.

# Album part
## Fetching album
### Scenario 1. Anonymous user without photo provide.
The anonymous user can only fetch out the public albums.

The public albums only protected with access code can be fetched out either, but the first photo inside won't be returned;

### Scenario 1a. Anonymous user with photo provide.
Provide photo normally stands for searching out the album which contains that photo.

Although it shall rarely happened in real life (I cannot figure out an useful end user case for this yet), but symmetrically, it is supported.

Technically speak, it will perform a filter upon the results coming from Scenario 1.

### Scenario 2. Signed in user, without photo provide.
Signed in user will fetch out not only the public albums but also his/her own albums; 

In another word, the album's 'CreatedBy' will be used in comparison with current user's id.

### Scenario 2a. Signed-in user, with photo provide.
Normally the end user case here is, assign the photo to albums. It requires to fetch out the assigned albums.

In codes, this scenario filtered out the output of Scenario 2.

## Fetching specified album
### Scenario 1. Anonymous user access a public album without access code.
This scenario actually mapping to 'Fetching photos for anonymous user with album id provided';

### Scenario 1a. Anonymous user access a public album with access code.
As it is described in Common part "Protected album with Access Code", the end user will be prompted with dialog to input the 'Access Code'. The photos within this album will be returned if and only if the access code is correct.

### Scenario 1b. Anonymous user access a non-public album.
It won't happen because the non-public albums won't be fetched out.

Anyhow, if it is come real, an "unauthorized" page is the result.

### Scenario 2. Signed-in user.
The Signed-in user access his/her album despite of the 'access code' setting.

This scenario actually mapping to 'Fetching photos for signed-in user with album id provided';


## Create album
The anonymous user cannot create an album. In UI part, it will leads to a 'prohibition' page.

In API part, it is protected by [Authorize] attributes with relevant policies or requirements.

## Update album metadata 
The anonymous user cannot update an album. In UI part, it will leads to a 'prohibition' page.

An album can only be changed by its own creator or an user with "Gallery Admin" role. The other signed-in user will be led to an 'unauthorized' page.

In API part, it is protected by [Authorize] attributes with relevant policies or requirements.

## Update album by organizing its photos
The anonymous user cannot update an album. In UI part, it will leads to a 'prohibition' page.

An album can only be changed by its own creator or an user with "Gallery Admin" role. The other signed-in user will be led to an 'unauthorized' page.

In API part, it is protected by [Authorize] attributes with relevant policies or requirements.

## Delete an album
The anonymous user cannot delete an album. In UI part, it will leads to a 'prohibition' page.

An album can only be removed by its own creator or an user with "Gallery Admin" role. The other signed-in user will be led to an 'unauthorized' page.

In API part, it is protected by [Authorize] attributes with relevant policies or requirements.

# Photo part
## Fetching photos
### Scenario 1. Anonymous user without album provide.
Without an album provides, the anonymous user will fetch out all photos which is public.


### Scenario 2. Anonymous user with album provide.

### Scenario 3. Signed-in user without album provide.

### Scenario 4. Signed-in user with album provide.

## Fetching specified photo - not necessary
## Upload a photo
## Update photo metadata
## Update photo by assigning to albums
## Delete a photo 
