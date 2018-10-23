# **Installation**
Search ChustaSoft.Services.StaticData.AspNet on NuGet public gallery


# **Configuration**

There is an extension method class that provides two different ways to configure the tool inside an ASPNET Core project, Startup class must contain one of the following options:

**1. By Automatic configuration**

`services.RegisterStaticDataServices(Configuration);`

In this case, without any additional info inside _appsettings.json_, default configuration will be setted up. Configuration by default does not configure any currency for data services, but it configures USD as base currency to compare requested ExchangeRates on demand

Optionally, custom configuration could be provided inside _appsettings.json_, here is an example:

`"StaticDataConfiguration": {`
    `"ApiDataPeferably": true,`
    `"BaseCurrency": "EUR",`
    `"ConfiguredCurrencies": [ "USD", "GBP" ]`
  `},`


**2. By manual configuration while registering**

`services.RegisterStaticDataServices(true, "EUR", new List<string> { "GBP", "USD" });`


# **Use**

Once the tool is installed on an ASPNET Core project, StaticData provides automatically a Controller inside the application, here you have all the availaible enpoints:

- Root path: api/staticdata
  - cities/{country}
  - cities  [Countries array on body]
  - countries
  - countries/{countryName}
  - countries/{alphaType}/{alphaCode} *
  - currencies
  - currencies/{currencySymbol}
  - exchangerates/{currencyFrom}/{currencyTo}/{date} **
  - exchangerates/latest/{currency}
  - exchangerates/historical/{currency}/{beginDate}/{endDate} **
  - exchangerates/bidirectional/{currencyFrom}/{currencyTo}/{date}
  - exchangerates/configured/latest
  - exchangerates/configured/historical/{beginDate}/{endDate} **


 *: Alpha types: Alpha3, Alpha2
 
 **: All date dormats: dd-MM-yyyy

[More information here](https://github.com/Xelit3/StaticData/blob/master/ChustaSoft.Services.StaticData.AspNet/Controllers/StaticDataController.cs)


Additionally, in case of need those services outside a controller, the only thing needed for using it is to inject one of the following services inside your custom implementation. All services are internally documented:

* [ICityService](https://github.com/Xelit3/StaticData/blob/master/ChustaSoft.Services.StaticData/Services/ICityService.cs)
* [ICountryService](https://github.com/Xelit3/StaticData/blob/master/ChustaSoft.Services.StaticData/Services/ICountryService.cs)
* [ICurrencyService](https://github.com/Xelit3/StaticData/blob/master/ChustaSoft.Services.StaticData/Services/ICurrencyService.cs)
* [IExchangeRateService](https://github.com/Xelit3/StaticData/blob/master/ChustaSoft.Services.StaticData/Services/IExchangeRateService.cs)

