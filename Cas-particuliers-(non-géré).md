# Problèmes de cas non gérés : 
## ConditionalExpression
### JAVA
```
public test(int a, int b) { // ------ +0.2 Complexity index (+0.2 atomic)
                return (a >= b) ? a : b; // ------- +0.6 Complexity index (+0.6 atomic)
}
```
### Typescript
```
test(a: number, b: number) { // ------- +0.3 Complexity index (+0.3 atomic)
                  return (a >= b) ? a : b; // ------- +1.7 Complexity index (+0.7 atomic, +1 structural)
              }
```
## Double colon (::)
### JAVA
```
public test() {
                return reduce(Math::max); // ------- +0.2 Complexity index (+0.2 atomic)
              }
```
### Typescript
```
test() { // -------------------------- +0.1 Complexity index (+0.1 atomic)
                return reduce(Math::max); // ------- +0.4 Complexity index (+0.4 atomic)
              }
```

## Aggregation
Java :
```
if(a && b && c) { // --------------------------------- +3.8 Complexity index (+0.8 atomic, +3 structural)
            
                }
                if(a && (b || c)) { // ------------------------------- +3.8 Complexity index (+0.8 atomic, +3 structural)
                  
                }
                if(a && b || c) { // --------------------------------- +5.8 Complexity index (+0.8 atomic, +2 aggregation, +3 structural)
                  
                }
```
Typescript :
```
if(a && b && c) { // --------------------------------- +3.8 Complexity index (+0.8 atomic, +3 structural)
            
                }
                if(a && (b || c)) { // ------------------------------- +3.8 Complexity index (+0.8 atomic, +3 structural)
                  
                }
                if(a && b || c) { // --------------------------------- +5.8 Complexity index (+0.8 atomic, +2 aggregation, +3 structural)
                  
                }
```
# Problèmes de complexité : 


**Java :**

 ```
Cas 1 : 
if (h == null || h.next == null) {  // ---------------- +5.0 Complexity index (+1.0 atomic, +2 aggregation, +2 structural)
    return h;  // ------------------------------------- +0.2 Complexity index (+0.2 atomic)
} 

Cas 2 :
while(twice.getNext() !=null &&  // -------------------------------- +5.7 Complexity index (+0.7 atomic, +2 aggregation, +3 structural)
    twice.getNext().getNext()!=null){ // ------------------------------ +2.5 Complexity index (+0.5 atomic, +2 structural)
    once = once.getNext(); // ----------------------------------------- +1.4 Complexity index (+0.4 atomic, +1 structural)
    twice = twice.getNext().getNext(); // ----------------------------- +2.5 Complexity index (+0.5 atomic, +2 structural)

}

Cas 3 :
LLNode test = new LLNode(new int[]{ 1, 2, 3, 4, 5,6, 7, 8, 9,10, 11,12,13,14,15,16,17,18,19,20}); // ------- +0.5 Complexity index (+0.5 atomic)

Cas 4 :
var desktopProduct = new DesktopProduct(); // ------------------------- +0.5 Complexity index (+0.5 atomic) 

Cas 5 :
public void setPrice(String price) {} // ------ +0.3 Complexity index (+0.3 atomic)

Cas 6 :
businessService = lookupService.getBusinessService(serviceType); // ------- +1.5 Complexity index (+0.5 atomic, +1 structural)        			
```
**Typescript :**
```
Cas 1 :
if (h == null || h.next == null) { // ------- +2.8 Complexity index (+0.8 atomic, +2 structural)    
    return h; // ------------------------------ +0.2 Complexity index (+0.2 atomic)
}

Cas 2 :
while(twice.getNext() !=null &&  // -------------------------------- +3.6 Complexity index (+0.6 atomic, +3 structural)
    twice.getNext().getNext()!=null){ // ------------------------------ +2.5 Complexity index (+0.5 atomic, +2 structural)
    once = once.getNext(); // ----------------------------------------- +1.4 Complexity index (+0.4 atomic, +1 structural)
    twice = twice.getNext().getNext(); // ----------------------------- +2.5 Complexity index (+0.5 atomic, +2 structural)

}

Cas 3 :
const test: LLNode = new LLNode([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20]); // ------- +2.5 Complexity index (+2.5 atomic)

Cas 4 :
let desktopProduct = new DesktopProduct(); // --------------------- +0.4 Complexity index (+0.4 atomic)

Cas 5 :
public setPrice(price: string): void {} // ------- +0.4 Complexity index (+0.4 atomic)

Cas 6 :
businessDelegate.setServiceType(ServiceType.JMS); // ------- +1.4 Complexity index (+0.4 atomic, +1 structural)

```

**Java :**
#### Erreur : calcule de complexité + parenthèse fermante 
```
public DateSerializer() {
        this(null);
    }
```
```
public DateSerializer() {
       this(null);
```
```
public DateSerializer(Class<LocalDateTime> t) {
       super(t);
    }
```
```
public DateSerializer(Class<LocalDateTime> t) { // ------ +0.3 Complexity index (+0.3 atomic)
       super(t);
```


### API Stream :
```
double tailleMoyenneDesHommes = employes // ---------- +0.3 Complexity index (+0.3 atomic)
                    .stream() // --------------------------------------- +1.1 Complexity index (+0.1 atomic, +1 structural)
                    .filter(e -> e.getGenre() == Genre.HOMME) // ------- +1.1 Complexity index (+0.1 atomic, +1 structural)
                    .mapToInt(e -> e.getTaille()) // ------------------- +1.1 Complexity index (+0.1 atomic, +1 structural)
                    .average() // -------------------------------------- +1.1 Complexity index (+0.1 atomic, +1 structural)
                    .orElse(0); // ------------------------------------- +1.1 Complexity index (+0.1 atomic, +1 structural)
```
### Call a method :
On ne détecte pas les appelles de méthodes sans le '**this**' la même chose en TS
```
public void hasAnyRole(IUserIdentity userIdentity, Role... roles) throws FunctionalException { // ------ +0.3 Complexity index (+0.3 atomic)
                    hasSiteAndAnyRole(userIdentity, null, roles); // ---------------------------------------------------- +0.4 Complexity index (+0.4 atomic)
                }
```
```
@Test public void testWithSimpleExceptionNoIvars() throws Exception { // ------ +0.2 Complexity index (+0.2 atomic)
                assertThat(backtrace.name) // ------------------------------------------------ +0.3 Complexity index (+0.3 atomic)
                .isEqualTo( // --------------------------------------------------------------- +1.1 Complexity index (+0.1 atomic, +1 structural)
                    Thread
                    .currentThread()
                    .getName());
             }
```
```
public ResponseEntity<List<AircraftVersionLightDto>> getAllAircraftVersions(@Nullable @RequestParam(value = "aircraftType", required = false) Long aircraftType) { // ------- +0.5 Complexity index (+0.5 atomic)
                    return ResponseEntity.ok().body(aircraftService.getAllAircraftVersion(List.of(aircraftType))); // ----------------------------------------------------------------------- +2.4 Complexity index (+0.4 atomic, +2 structural)
                }
```
```
public ResponseEntity<List<RoleDto>> getRolesOfUser(Authentication authentication, @PathVariable("userId") Long userId) throws FunctionalException{ // ------- +0.8 Complexity index (+0.8 atomic)
                    return ResponseEntity.ok().body(userService.getRolesOfUser(userId)); // ---------------------------------------------------------------------------------- +2.4 Complexity index (+0.4 atomic, +2 structural)
                }
```

Le toList n'est pas pris en compte :

```
public <T extends Object, U extends Object> ResponseEntity<List<T>> ok(List<U> objects, Function<U, T> objectToDto) { // ------ +1.0 Complexity index (+1.0 atomic)
                                List<T> dtos = objects.stream().map(objectToDto).collect(Collectors.toList());  // ----------------------------- +3.8 Complexity index (+0.8 atomic, +3 structural)
                                return ok(dtos);  // ------------------------------------------------------------------------------------------- +0.3 Complexity index (+0.3 atomic)
                            }
```

### Throw :
```
public void hasSiteAndAnyRole(IUserIdentity userIdentity, Long siteId, Role... roles) throws FunctionalException { // ------ +0.5 Complexity index (+0.5 atomic)
                    boolean noSiteAccess = (siteId == null ? false : !siteId.equals(userIdentity.getSiteId())); // -------------------------- +0.5 Complexity index (+0.5 atomic)
            
                    if ( noSiteAccess || Stream.of(roles).noneMatch(userIdentity.getUserRole()::equals) ){ // ------------------------------- +4.8 Complexity index (+0.8 atomic, +4 structural)
                        throw new ForbiddenException("No access to site or no required role")
                                .addMessage("common.access.forbidden"); // ------------------------------------------------------------------ +0.2 Complexity index (+0.2 atomic)
                    }
                }
```

### Test : 
```
@Test
                public void asSimpleUser_hasOneUserFeature() throws Exception { // ---------------------------------------------------- +0.2 Complexity index (+0.2 atomic)
                    dataSetInitializer.createUserFeature(FeatureCode.ROUTING, dataset.user_simpleUser, EnumRightLevel.READ); // ------- +1.8 Complexity index (+0.8 atomic, +1 structural)
            
                    asUser = dataset.user_simpleUser; // ------------------------------------------------------------------------------ +0.4 Complexity index (+0.4 atomic)
                    expectedStatus = HttpStatus.OK; // -------------------------------------------------------------------------------- +0.4 Complexity index (+0.4 atomic)
            
                    check().andExpect(jsonPath("$.features", hasItem(allOf( // -------------------------------------------------------- +1.2 Complexity index (+0.2 atomic, +1 structural)
                                hasEntry("code", FeatureCode.ROUTING.name()),
                                hasEntry("rightLevel", EnumRightLevel.READ.name())
                            ))));
                }
```