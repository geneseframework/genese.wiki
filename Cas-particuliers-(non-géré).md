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

### Problèmes dans la gestion des ifs et des whiles 
**java :**

 ```
if (h == null || h.next == null) {  // ---------------- +5.0 Complexity index (+1.0 atomic, +2 aggregation, +2 structural)
    return h;  // ------------------------------------- +0.2 Complexity index (+0.2 atomic)
} 

while(twice.getNext() !=null &&  // -------------------------------- +5.7 Complexity index (+0.7 atomic, +2 aggregation, +3 structural)
    twice.getNext().getNext()!=null){ // ------------------------------ +2.5 Complexity index (+0.5 atomic, +2 structural)
    once = once.getNext(); // ----------------------------------------- +1.4 Complexity index (+0.4 atomic, +1 structural)
    twice = twice.getNext().getNext(); // ----------------------------- +2.5 Complexity index (+0.5 atomic, +2 structural)

}
```
**Typescript :**
```
if (h == null || h.next == null) { // ------- +2.8 Complexity index (+0.8 atomic, +2 structural)    
    return h; // ------------------------------ +0.2 Complexity index (+0.2 atomic)
}

while(twice.getNext() !=null &&  // -------------------------------- +3.6 Complexity index (+0.6 atomic, +3 structural)
    twice.getNext().getNext()!=null){ // ------------------------------ +2.5 Complexity index (+0.5 atomic, +2 structural)
    once = once.getNext(); // ----------------------------------------- +1.4 Complexity index (+0.4 atomic, +1 structural)
    twice = twice.getNext().getNext(); // ----------------------------- +2.5 Complexity index (+0.5 atomic, +2 structural)

}
```


