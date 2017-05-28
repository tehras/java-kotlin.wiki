<center><h1>Basics</h1></center>

***
<center><h2>Variables</h2></center>

**Java**

```java
   final int a = 0;
   final int b = 1;
    
   int c = 0;
   c = 1;

```
**Kotlin**

```kotlin
   //val is immutable
   val a: Int = 0
   val b = 1 //Int is implied
   
   //var is mutable
   var c: Int = 0
   c = 1
```

***

<center><h2>Nullability</h2></center>

**Java**

```java
	//Simple Synthax
	Date today = null;
	long t1 = today.getTime(); //NullPointerException
```

**Kotlin**

```kotlin
	//Simple Synthax
	val today: Date? = null
	//do
	val t1 = today?.time //t1 = null
	val t2 = today?.time ?: 0L //t2 = 0L
	
	//do not
	val t4: Long = today.time //Compilation Error!
	val t3 = today!!.time //NullPointer Exception DO NOT USE '!!'
```

**Java** - Android example

```java 

	//Examples
	TextView profileFirstName = (TextView) findViewById(R.id.first_name);
	TextView homePhoneNumber = (TextView) findViewById(R.id.home_number);
        
	Profile profile = dataSource.getProfile();
        
	if(profile != null){
		profileFirstName.setText(profile.getFirstName());
		if (profile.getNumbers() != null) {
			homePhoneNumber.setText(profile.getNumbers().getHomeNumber());
		} else {
			homePhoneNumber.setText("N/A");
		}
	} else {
		profileFirstName.setText("Default");
	}
```

**Kotlin** - Android example

```kotlin
	val profileFirstname = findViewById(R.id.first_name) as TextView //use 'as' to cast
	val homePhoneNumber = findViewById(R.id.home_number) as TextView

	val profile = dataSource.getProfile()
	
	profileFirstname.text = profile?.firstName ?: "Default" //Optionals with Elvis expression
	homePhoneNumber.text = profile?.numbers?.homeNumber ?: "N/A" //Optionals Chaining! 

```