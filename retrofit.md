### Dapat menambah sendri di class APIManager untuk masing" repo

    // Contoh
    private static UserRepo userRepo;
    public static UserRepo getUserRepo(){
        if(userRepo == null){
            userRepo = getClient().create(UserRepo.class);
        }
        return userRepo;
    }

### Penggunaan

    Call<Model> call

    // Jika tidak mengedit APIManager
    // Harus buat public pada function getclient() pada class APIManager
        Repo repo = APIManager.getclient().create(Repo.class);
        call = repo.test();

    // Jika edit APIManager seperti header sebelumnya
        call = APIManager.getUserRepo().test();
        call.enqueue(new APICallback<String>() {
            @Override
            public void onSuccess(Call<String> call, Response<String> response) {
                super.onSuccess(call, response);
            }

            @Override
            public void onCreated(Call<String> call, Response<String> response) {
                super.onCreated(call, response);
            }

            @Override
            public void onNotFound(Call<String> call, Response<String> response) {
                super.onNotFound(call, response);
            }

            @Override
            public void onUnauthorized(Call<String> call, Response<String> response) {
                super.onUnauthorized(call, response);
            }

            @Override
            public void onForbidden(Call<String> call, Response<String> response) {
                super.onForbidden(call, response);
            }

            @Override
            public void onError(Call<String> call, Response<String> response) {
                super.onError(call, response);
            }

            @Override
            public void onResponse(Call<String> call, Response<String> response) {
                super.onResponse(call, response);
            }

            @Override
            public void onFailure(Call<String> call, Throwable t) {
                super.onFailure(call, t);
            }
        });