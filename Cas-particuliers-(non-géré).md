# Le cast

 ```
static long segsieve(ArrayList<Integer> primes){
    long p = (long)primes.get(0);
    return p;
}
```


# L'assert

TO DO

# Nouveau problèmes : 

### Problèmes dans la gestion des ifs  
**java :**

 ```
if (h == null || h.next == null) {  // ---------------- +5.0 Complexity index (+1.0 atomic, +2 aggregation, +2 structural)
    return h;  // ------------------------------------- +0.2 Complexity index (+0.2 atomic)
} 
```
**Typescript :**
```
if (h == null || h.next == null) { // ------- +2.8 Complexity index (+0.8 atomic, +2 structural)    
    return h; // ------------------------------ +0.2 Complexity index (+0.2 atomic)
}
```


