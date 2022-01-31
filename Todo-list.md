# Unsupported yet：
1. Flash operations
# Bugs/partial support:
1. Batch memory reading(writing?)
2. `reset` command, buggy due to WCH not implementing `dmstatus` correctly  
   workaround: use `reset halt` instead