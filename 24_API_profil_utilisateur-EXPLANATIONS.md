This issue creates the user API. It's an interface between different systems, here it dialogues with the database through Prisma, to get informations about the users.

Those informations should be vetted and only a logged user should be able to modify his own informations. 

Email and Pasword should never be displayed on a public profile or be accessible through /api/users/<username>.

