### 如何使用 **Qf.Core.AutoMapper** 来完成对象映射

#### WebApi项目

在静态类`CustomExtensionsMethods`添加以下扩展方法:
```
public static IServiceCollection AddAutoMapper(this IServiceCollection services, IConfiguration configuration)
{
    services.AddAutoMapperObjectMapper();
    services.Configure<AutoMapperOptions>(options =>
    {
        options.AddProfile<ApplicationAutoMapperProfile>();
    });
    return services;
}
```

在`Startup`类的`ConfigureServices`方法中引用该扩展方法:
```
public void ConfigureServices(IServiceCollection services)
{
    services.AddAutoMapper(Configuration);
    ...
}
```
同时在`Configure`方法中使用`AutoMapper`的扩展方法`UseQfAutoMapper`:
```
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    ...
    app.UseHttpsRedirection();

    _**app.UseQfAutoMapper();**_

    app.UseRouting();
    ...
}
```
#### Application项目
引用`Qf.Core.AutoMapper`NuGet包
添加`Profile`映射配置文件
```
public class ApplicationAutoMapperProfile : Profile
{
    public ApplicationAutoMapperProfile()
    {
        //在这里添加要映射的对象及其相关配置
        CreateMap<CreateTodoTaskInput, TodoTask>();
    }
}
```

