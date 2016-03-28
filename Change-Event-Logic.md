#Org Change Event Logic:


## org A -> Historic org A

(Assume that org A is active)

##org A -> org B

1. Create ChangeEvent
2. Create org B
3. Search org:Memberships for org:organization relationships to A
  - QUESTION: What does "having an end date entail"? That an end date is set and the day is before or on Today's date?
  - if they have an end date on their org:memberDuring, leave them alone 
  - if they do not have an end date, change org:organziation relationship from A to B
4.  
5. add lna:wasActive interval to A
6. recursively serialize org:subOrganizationOf relationships for A up to root
7. add lna:historicPlacement to A, store serialization in it
8. migrate org:suborganizationOf and org:hasSubOrganization from A to B. (A should have no relationships left at this point, 8. other than to changeEvents and Memberships that are no longer active)
9. set ChangeEvent relationships to A and B

##org A -> org B & org C

1. create ChangeEvent
2. create org B & C
3. set primary child org, either B or C.
4. search org:Memberships for org:organization relationships to A
   - if they have an end date on their org:memberDuring, leave them alone
- if they do not have an end date, change org:organziation relationship from A to primary child org
add lna:wasActive interval to A
recursively serialize org:subOrganizationOf relationships for A up to root
add lna:historicPlacement to A, store serialization in it
migrate org:suborganizationOf and org:hasSubOrganization from A to primary child org. (A should have no relationships left at this point, other than to changeEvents and Memberships that are no longer active)
set ChangeEvent relationships to A, B, and C

##org A & org B -> org C

create ChangeEvent
create org C
search org:Memberships for org:organization relationships to A & B
- if they have an end date on their org:memberDuring, leave them alone
- if they do not have an end date, change org:organziation relationship from A/B to C
add lna:wasActive interval to A & B
recursively serialize org:subOrganizationOf relationships for A & B up to root
add lna:historicPlacement to A & B, store serialization in it
migrate org:suborganizationOf and org:hasSubOrganization from A & B to C. (A & B should have no relationships left at this point, other than to changeEvents and Memberships that are no longer active)
set ChangeEvent relationships to A, B, and C
