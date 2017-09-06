# Nullness annotations

We are using the Eclipse JDT nullness annotations.

As long as we do not fully agree about the usage of that annotations its usage is described here and not in the coding guidelines.

## OSGi manifest

Add the following line `org.eclipse.jdt.annotation;resolution:=optional` to your `Import-Package` section of your OSGi manifest.

## Latest summary

Comments like "ensure correct usage" should be seen as "if the Eclipse IDE nullness checking has been enabled".

See e.g. https://github.com/eclipse/smarthome/pull/4080#issuecomment-325375800 and https://github.com/eclipse/smarthome/pull/4080#issuecomment-325434657

* If a function argument or parameter is not annotated, it could be null.
* Use `@NonNull` annotation for function arguments that must not be null to ensure correct usage.
* Use `@Nullable` for return values if they could be null, to ensure the caller handles the return value correctly.
* Don't use `@Nullable` on function parameters.
   * That is the point we do not agree at the moment.
*  Use `@NonNull` for return types to state that null must not be returned and the consumer could rely on it.
   * This is something we currently think about.
