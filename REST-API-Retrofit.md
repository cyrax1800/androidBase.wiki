## Repository
### Registering Repo
Register your retrofit interface Endpoint by calling following code in anywhere. **(Recommend: place it on your Application Class)**
```java
    APIManager.registerRepository(UserRepo.class);
```
### Getting your Repo
Following code is to get your endpoint interface function.
```java
    APIManager.getRepository(UserRepo.class);
```

# Interceptor
This base interceptor is already provided with `HttpLoggingInterceptor` from OkHttp and JWT session token in header from class `SessionInterceptor`.
### Registering Interceptor
Register your retrofit interceptor by adding following function on your Application class before call `super.onCreate();`
```java
    APIManager.addInterceptor(new SessionInterceptor());
```

# Response
You can use a generic response which extends base Response. All return reponse data result from server must be inside of key `data`.
**Response.java**
```java
    public class Response {
        public int code;
        public String message;
    }
```
**GenericResponse.java**
```java
    public class GenericResponse<T> extends Response{
        @SerializedName("data")
        public T data;
    }
```
As expected response json from server.
```json
    {
        ...
        "data":"Your data is here. can has value as object, list, int, string, etc"
        ...
    }
```

# API Callback function
`APICallback.java` is an abstract class. Following is provider callback function in retrofit response.
```java
    public void onSuccess(Call<T> call, Response<T> response) //Call from 200
    public void onCreated(Call<T> call, Response<T> response) //Call from 201
    public void onNotFound(Call<T> call, Response<T> response) //Call from 404
    public void onUnauthorized(Call<T> call, Response<T> response) //Call from 401
    public void onForbidden(Call<T> call, Response<T> response) //Call from 403
    public void onError(Call<T> call, Response<T> response) //Call from 400, 500
    public void onUnprocessableEntity(Call<T> call, Response<T> response) //Call from 422
    public void onNoContent(Call<T> call, Response<T> response) //Call from 204
    @Override
    public void onFailure(Call<T> call, Throwable t) //Call when error in retorfit response or request.
```

### How to use
**ExampleRepo.java**
```java
    public interface UserRepo {
        @Headers("Accept: application/json")
        @GET("me")
        Call<GenericResponse<User>> getOwnData();
    }
```

Somewhere in your class.
```java
    Call<GenericResponse<User>> call;
    call = APIManager.getRepository(UserRepo.class).getOwnData();
    call.enqueue(new APICallback<GenericResponse<User>>() {
        @Override
        public void onSuccess(Call<GenericResponse<User>> call, Response<GenericResponse<User>> response) {
            super.onSuccess(call, response);
            // Implement your logic here
            User user = response.body().data;
        }

        @Override
        public void onError(Call<GenericResponse<User>> call, Response<GenericResponse<User>> response) {
            super.onError(call, response);
            // Implement your logic here
        }

        @Override
        public void onFailure(Call<GenericResponse<User>> call, Throwable t) {
            super.onFailure(call, t);
            // Implement your logic here
        }
    });
```