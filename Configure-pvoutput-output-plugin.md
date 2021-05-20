The pvoutput output plugin is configured using the section `output.pvoutput:`. For more information [see also the information in README.md](/jbouwh/omnikdatalogger#pvoutput-plugin-settings-in-the-section-outputpvoutput-of-appsyaml-or-configini).

To enable the plugin, additional you need to [configure the `output` key at the section `plugins:`](/jbouwh/omnikdatalogger#plugin-settings-in-the-section-plugins-of-appsyaml-or-configini). 

### Preparing pvoutput API key
Create your pvoutput account at (https://pvoutput.org/register.jsp).
[Enable API access](https://pvoutput.org/help.html#api). Wgen you add your system, you will notice the System Id that was generated. You will need thus id as well.
### Aggregating multiple inverters/plants.
If you have more than one inverter producing data, you can calculate total energy generation and power over all systems. To enable this config, add your pvoutput System Id to the [output.pvoutput] section. If you do not configure a System Id here, you must configure System Id at you [plant specific configuration settings section](/jbouwh/omnikdatalogger#plant-specific-settings-in-the-section-plantplant_id-of-appsyaml-or-configini).
### Use of temperature
Omnik data logger enables you to add temperature to pvoutput. Set key `use_temperature` to `true`. If you are using the localproxy or tcpclient you can use the inverters temperature. Setting the key `use_inverter_temperature` to `true` will enable this feature. When using the `solarmanpv` or `omnikportal` client, you need to configure the `openweather` [configuration section](/jbouwh/omnikdatalogger#openweathermap-settings-in-the-section-openweathermap-of-appsyaml-or-configini).
### Publishing voltage
PVoutput also supports publising the voltage. You can choose which voltage field you want to publish. Set the key `publish_voltage` to `voltage_ac_max` to use the highest voltage over all fases. If you have a DSMR smart meter integrated as well, then you can also use `net_voltage_max` in case you cannot use `localproxy` or `tcpclient`. During sun down you can fallback publishing DSMR net voltage by setting key `net_voltage_fallback` to e.g.  `net_voltage_max`. Omnik data logger will then automatically fall back using your smart meter provided data.
> Note that only DSMR 5 and 5B support publishing the net voltage.