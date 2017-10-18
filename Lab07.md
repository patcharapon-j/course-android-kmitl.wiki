# Retrofit + OKHttp

ในการสร้างแอพพลิเคชั่น เราต้องมีกาาติดต่อกับตัว Server เพื่อแลกเปลี่ยนข้อมูลบ่อยครั้งมาก โดยเราจะใช้ Retrofit และ OKHttp ในการช่วย

![Screen Shot 2560-10-18 at 13.48.03](/Users/patcharaponjoksamut/Desktop/Screen Shot 2560-10-18 at 13.48.03.png)

## Client-Server

ในโครงสร้างแบบ Client-Server ตัว Mobile App (Client) จะทำการส่ง Request ไปหา Server ในรูปแบบของ HTML และ ตัว Server จะส่งข้อมูลกลับมา ซึ่งในกรณีนี้เราจะให้อยู่ในรูปแบบของ Json

### Json

เป็นหนึ่งในรูปแบบของข้อมูลที่เราจะได้รับมาจาก Server ซึ่งมีรูปแบบคล้ายคลึงกับ Dictionary คือ มีการเข้าถึงข้อมูลในรูปแบบของ Key-Value

```json
{
  "fname": "Patcharapon",
  "lname": "Joksamut",
  "email": "example@email.com",
  "course":[
    {
    	"course_name": "Mobile Device Programming",
    	"course_code": "29854393"
  	},
    {
    	"course_name": "Software Enginnering",
    	"course_code": "29854321"
  	}
  ],
  "gpa": "4.00"
}
```



# Send Request to API

​	เพื่อที่จะดึงจ้อมูลมาจาก Server เราจึงต้องส่ง Request เพื่อขอข้อมูล โดยจะมี API รองรับอยู่ ใน Lab นี้มีการส่ง Request 2 แบบคือ

### Get

​	ใช้ในการขอข้อมูลเป็นหลัก

###Post

​	ใช้ในการส่งข้อมูลเพื่อนำให้ Server นำไปใช้ต่อ



## Add Dependency

​	ก่อนที่เราจะใช้ Retrofit และ OKHttp ใน project ของเราได้นั้น เราต้องเพิ่มเข้าไปใน project ของเราก่อน ซึ่งสามารถทำได้โดย

####1. เพิ่ม Permission เพื่อติดต่อกับ Internet ลงใน Manifest

```java
<uses-permission android:name="android.permission.INTERNET"/>
```

#### 2. เพิ่ม Retrofit และ OKHttp ลงใน build.gradle

```java
compile 'com.squareup.retrofit2:retrofit:2.3.0'
compile 'com.google.code.gson:gson:2.8.1'
compile 'com.squareup.retrofit2:converter-scalars:2.3.0'
compile 'com.squareup.retrofit2:converter-gson:2.3.0' 
```



## Making Request

​	เมื่อเราเพิ่ม Retrofit และ OkHttp แล้ว เราจะเตรียม Interface และ Method เพื่อนำไปใช้

#### 1. สร้าง Interface API

```java
public interface Api {
	String BASE = "https://us-central1-retrofit-course.cloudfunctions.net";
	@GET("/getProfile")
	Call<UserProfile> getProfile(@Query("user") String user);
} 
```

​	BASE เป็น url ของ server ที่เราจะส่ง Request ไป



#### 2. สร้าง Method ในการติดต่อกับ API

```java
private void getUserProfile(String name) {
 	OkHttpClient client = new OkHttpClient.Builder().build();
 	Retrofit retrofit = new Retrofit.Builder()
			.baseUrl(Api.BASE)
			.client(client)
			.addConverterFactory(GsonConverterFactory.create())
			.build();
 	Api api = retrofit.create(Api.class);
 	api.getProfile(name).enqueue(new retrofit2.Callback<UserProfile>() {
 		@Override
 		public void onResponse(retrofit2.Call<UserProfile> call, retrofit2.Response<UserProfile> response) 
 		{
 			Log.d(TAG, "onResponse: " + response.body());
 		}
		@Override
 		public void onFailure(retrofit2.Call<UserProfile> call, Throwable t)
		{
 			Log.d(TAG, "onFailure");
 		}
	});
}
```

ใน Method *onResponse* จะถูกเรียกเมื่อได้รับการตอบกลับมาแล้ว และ payload จะอยู่ใน 

```jav
response.body()
```
