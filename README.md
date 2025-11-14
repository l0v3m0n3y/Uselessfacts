# Uselessfacts
api for uselessfacts.jsph.pl useless facts site
# main
```cpp
#include "Uselessfacts.h"
#include <iostream>

int main() {
   Uselessfacts api;

    auto facts = api.get_today_facts().then([](json::value result) {
        std::cout << "Search results: " << result.serialize() << std::endl;
    });
    facts.wait();
    
    return 0;
}
```

# Launch (your script)
```
g++ -std=c++11 -o main main.cpp -lcpprest -lssl -lcrypto -lpthread -lboost_system -lboost_chrono -lboost_thread
./main
```
