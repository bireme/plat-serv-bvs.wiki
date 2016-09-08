# Minutes
## Attendees
* Heitor Barbieri
* Marcos Luis Mori
* Renato Murasaki
* Vinícius Antonio
* Wilson Moura

## Conclusions

1. Plat-serv-bvs will allow login of users from BIREME Account service, from current AD (LDAP) and from social media accounts. Users from VHL and LILACS networks can login with the same authentication already used on FI-Admin service. VHL users can create login using AD or Facebook and Google accounts.
1. Plat-serv-bvs will use Google and Facebook RedDes accounts in order to login users from these social networks using oauth authentication
1. When users login with social media accounts, plat-serv-bvs will store user data on AD.