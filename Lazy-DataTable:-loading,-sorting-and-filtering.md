Example of *data table* who uses a *lazy data model*:

```xml
<p:dataTable value="#{managedBean.lazyDataModel}"
             lazy="true">
    <!-- ... -->
</p:dataTable>
```

```java
import org.primefaces.model.LazyDataModel;

@ManagedBean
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
@ManagedBean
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

The **target type** can be determined dynamically from the type of templatised class `QuerydslLazyDataModel<T>`.

Only the **service** must be set at instanciation:
```java
@ManagedBean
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