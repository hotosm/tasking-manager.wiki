For one reason or another, you may be interested in exposing a feature only to certain users. This could be either role-based (e.g. project manager), level-based (beginner versus advanced), or expert mode-based. You can accomplish these in Angular on the frontend and should also check on the backend.

## Role-based

For administrators
```
profileCtrl.userDetails.role === 'ADMIN'
```

For project managers
```
profileCtrl.userDetails.role === 'PROJECT_MANAGER'
```

## Level-based
For advanced
```
profileCtrl.userDetails.mappingLevel === 'ADVANCED'
```

For intermediate
```
profileCtrl.userDetails.mappingLevel === 'INTERMEDIATE'
```

For beginner
```
profileCtrl.userDetails.mappingLevel === 'BEGINNER'
```

### Expert mode
```
projectCtrl.userDetails.isExpert
```