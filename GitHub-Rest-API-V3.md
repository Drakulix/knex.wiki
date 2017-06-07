# Overview

This is a little overview about organizations and teams in Github.

The Github API is accessable over http://api.github.com. The format of the data is:
sending: JSON
receiving: JSON


Before you can edit the organization (or team -) membership, you have to authenticate on the Github API v3. There exist three types of authentifications:

Basic Authentification:


	curl -u „username“ https://api.github.com

Oauth2 Token (sent in a header)
    

    curl -H "Authorization: token OAUTH-TOKEN" https://api.github.com

Oauth2 Token (sent in a parameter)
	

    curl https://api.github.com/?access_token=OAUTH-TOKEN


# Organization

## Members list

    GET /orgs/:org/members

You can add a parameter for filtering the result:

Parameters:
* Name: Filter (Type: String):
  * 2fa_disabled: Members without two-factor authentification enabled
   * all: List all members:
    * default: all 


Response:


    Status 200: OK 
and list all members


## Add a member

**Requirements**: The authenticated user must be an organization owner. You can not add a member to an organization directly. You only send an invitation. 


    PUT /orgs/:org/memberships/:username

Parameter: 
* Name: Role (Type: String):
   * admin: The user will become an owner of the organization
   * member: The user will become an non-owner of the organization
   * default: member

Response:


    Status 200: OK

## Remove a member

If the user is a member of the organization, then the member will be removed from the membership. Otherwise the inivitation will be canceled.


    DELETE /orgs/:org/memberships/:username

Response:


    Status 204: No Content

## List pending organization invitation

    GET /orgs/:org/invitations

Response:


    Status 204: OK

# Teams
## List teams

    GET /orgs/:org/teams


Response:


    Status: 200 OK

## Get team

Gets the team with the given ID

    GET /teams/:id

Reponse:


    Status: 200 OK

## Create team

Requirements: The authentificated user must be a member of the organization.


    POST /orgs/:org/teams

Parameters:

* Name: name (Type: String)
    * Required: The name of the team
* Name: description (Type: String)
    * The description of the team
* Name: maintainers (Type: Array of Strings)
    * The logins of organization members to add as maintainers of the team
* Name: repo_names (Type: Array of Strings)
    * The full name (e.g., "organization-name/repository-name") of repositories to add the team to
* Name: privacy (Type: String)
    * Level of privacy
         * secret: only visible to all members of this organization of this team
         * closed: visible to all members of this organization
         * Default: secret
* Name: permission (Type: String)
    * The permission that new repositories will be added to the team with when none is specified
         * pull: team members can pull, but not push to or administer newly-added repositories
         * push: team members can pull and push, but not administer newly-added repositories.
         * admin: team members can pull, push and administer newly-added repositories
         * Default: pull

Reponse

    Status: 201 Created

## Edit teams

**Requirements**: The authentificated user must either be an owner of the organization that the team is associated with, or a maintainer of the team.


    PATCH /teams/:id

Parameters:

* Name: name (Type: String)
    * Required: The name of the team
* Name: description (Type: String)
    * The description of the team
* Name: privacy (Type: String)
    * Level of privacy
         * secret: only visible to all members of this organization of this team
         * closed: visible to all members of this organization
         * Default: secret
* Name: permission (Type: String)
    * The permission that new repositories will be added to the team with when none is specified
         * pull: team members can pull, but not push to or administer newly-added repositories
         * push: team members can pull and push, but not administer newly-added repositories.
         * admin: team members can pull, push and administer newly-added repositories
         * Default: pull

Response

    Status: 200 OK

## Add or update team membership

You can not add a member to a team directly. You only send an invitation. If the user is already a member of the team, this endpoint will update the role of the team member's role. **Requirements**: The authentificated user must either be an owner of the organization that the team is associated with, or a maintainer of the team.

    PUT /teams/:id/memberships/:username

Parameters:

* Name: Role (Type String)
    * member: a normal member of the team
    * maintainer: a team maintainer. Able to add/remove other team 
    * Default: member

Response

    Status: 200 OK




## Remove team membership

**Requirements**: The authentificated user must either be an owner of the organization that the team is associated with, or a maintainer of the team.  This does not delete the user, it just removes their membership from the team.

    DELETE /teams/:id/memberships/:username

Reponse

    Status: 204 No Content