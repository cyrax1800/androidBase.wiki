### Cek permission
    if(PermissionsUtils.shouldShowRequestPermission(this,PermissionsUtils.PERMISSIONS_STORAGE) &&
                PermissionsUtils.isPermissionGranted(this,PermissionsUtils.PERMISSIONS_STORAGE,false))
            PermissionsUtils.showExplanation(this,
                    "Storage Permission",
                    "You will be write item",
                    PermissionsUtils.PERMISSIONS_STORAGE,
                    PermissionsUtils.REQUEST_STORAGE);

### Request Permission
    PermissionUtils.requestPermission(this,PermissionUtils.PERMISSIONS_STORAGE, PermissionUtils.REQUEST_STORAGE);