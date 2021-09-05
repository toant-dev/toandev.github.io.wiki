# Why Use Realm

* Object-Oriented
```swift
// Define your models like regular Swift classes
class Dog: Object {
    @objc dynamic var name = ""
    @objc dynamic var age = 0
}
class Person: Object {
    @objc dynamic var _id = ""
    @objc dynamic var name = ""
    @objc dynamic var age = 0
    // Create relationships by pointing an Object field to another Class
    let dogs = List<Dog>()
    
    override static func primaryKey() -> String? {
        return "_id"
    }
}
// Use them like regular Swift objects
let dog = Dog()
dog.name = "Rex"
dog.age = 1
print("name of dog: \(dog.name)")

// Get the default Realm
let realm = try! Realm()
// Persist your data easily with a write transaction 
try! realm.write {
    realm.add(dog)
}
```

* Live Objects
```swift
// Open the default realm.
let realm = try! Realm()

var token: NotificationToken?

let dog = Dog()
dog.name = "Max"

// Create a dog in the realm.
try! realm.write {
    realm.add(dog)
}

//  Set up the listener & Observe object notifications.
token = dog.observe { change in
    switch change {
    case .change(let properties):
        for property in properties {
            print("Property '(property.name)' changed to '(property.newValue!)'");
        }
    case .error(let error):
        print("An error occurred: (error)")
    case .deleted:
        print("The object was deleted.")
    }
}

// Update the dog's name to see the effect.
try! realm.write {
    dog.name = "Wolfie"
}
```

* Fully Encrypted
```swift
// Generate a random encryption key
val key = ByteArray(64)
SecureRandom().nextBytes(key)

// Set the encryption key in the config and open the realm
val config = RealmConfiguration.Builder()
    .encryptionKey(key)
    .build()

val realm = Realm.getInstance(config)

// Use the realm as normal
val dog = realm.where<Dog>().equalTo("name", "Fido").findFirst()
```

* Fast Querying
Lazy loading and a zero-copy architecture mean complex queries complete in microseconds.

* Cross-Platform
Use a single database to build all your apps, on any major platform. Mobile, desktop and IoT.

* Open Source
Realm is distributed under the Apache 2.0 license and backed by MongoDB.

* Data Sync
The MongoDB Realm Sync service makes it simple to keep data in sync across users, devices, and your backend in real-time.