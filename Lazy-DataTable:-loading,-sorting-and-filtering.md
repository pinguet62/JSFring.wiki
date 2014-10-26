Example of *managed bean* who uses a *lazy data model*:
```java
import org.primefaces.model.LazyDataModel;

class ManagedBean {
	LazyDataModel<User> lazyDataModel;
	
	LazyDataModel<User> getLazyDataModel() {
		return lazyDataModel;
	}
}
```

## Basic usage

The base implementation of `QuerydslLazyDataModel` need only the **service** and the **target type** of objects:
```java
class UsersManagedBean {
	// attribute
	// getter
	
	@Autowired UserService userService;
	
	@PostConstruct
	void init() {
		lazyDataModel = new QuerydslLazyDataModel<User>(userService, QUser.user);
	}
}
```

## Overload

The base implementation can be overload:
```java
class UserLazyDataModel extends QuerydslLazyDataModel<User> {
	UserLazyDataModel(UserService service) {
		super(service);
	}
	
	// overrides
}
```

Only the **service** must be set, the **target type** can be set dynamically:
```java
class UsersManagedBean {
	// attribute
	// getter
	
	@Autowired UserService userService;
	
	@PostConstruct
	void init() {
		lazyDataModel = new UserLazyDataModel(userService);
	}
}
```