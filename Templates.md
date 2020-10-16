1. [Data Channel List](#data-channel-list)
2. [Time Series Data](#time-series-data)
3. [Comments](#comments)

## Data Channel List
Example of Data Channel List schema in JSON.
```json
{
  "Package": {
    "Header": {
      "ShipID": "IM01234567",
      "DataChannelListID": {
        "ID": "DataChannelList.xml",
        "TimeStamp": "2016-01-01T00:00:00Z"
      },
      "Author": "Author 1",
      "DateCreated": "2015-12-01T00:00:00Z",
      "nr:CustomHeaderElement": "Vender specific headers"
    },
    "DataChannelList": {
      "DataChannel": [
        {
          "DataChannelID": {
            "LocalID": "/Naming_Rule/MainEngine/AirCooler1/CoolingFreshWater/OUT/Temp",
            "ShortID": "0010",
            "NameObject": {
              "NamingRule": "Naming_Rule",
              "nr:CustomNameObject": "Vender specific NameObject"
            }
          },
          "Property": {
            "DataChannelType": {
              "Type": "Inst",
              "UpdateCycle": "1"
            },
            "Format": {
              "Type": "Decimal",
              "Restriction": {
                "FractionDigits": "1",
                "Max Inclusive": "200.0",
                "Min Inclusive": "-150.0"
              }
            },
            "Range": {
              "High": "150.0",
              "Low": "0.0"
            },
            "Unit": {
              "UnitSymbol": "°C",
              "QuantityName": "Temperature"
            },
            "QualityCoding": "OPC_Quality",
            "Name": "M/E #1 Air Cooler CFW OUT Temp",
            "Remarks": "Location: ECR, Manufacturer: AAA Company, Type: TYPE-AAA",
            "nr:CustomProperty Element": "Vender specific Property"
          }
        },
        {
          "DataChannelID": {
            "LocalID": "/Naming_Rule/MainEngine/AirCooler1/CoolingFreshWater/Out/Press",
            "ShortID": "0020",
            "NameObject": {
              "NamingRule": "Naming_Rule",
              "nr:CustomNameObject": "Vender specific NameObject"
            }
          },
          "Property": {
            "DataChannelType": {
              "Type": "Average",
              "UpdateCycle": "60",
              "CalculationPeriod": "3600"
            },
            "Format": {
              "Type": "Integer",
              "Restriction": {
                "FractionDigits": "1",
                "MaxInclusive": "200.0",
                "MinInclusive": "-150.0"
              }
            },
            "Range": {
              "High": "150.0",
              "Low": "0.0"
            },
            "Unit": {
              "UnitSymbol": "°C",
              "QuantityName": "Temp"
            },
            "QualityCoding": "OPC_QUALITY",
            "Name": "M/E #1 Air Cooler CFW OUT Average Temp",
            "Remarks": "Location: ECR, Manufacturer: AAA Company, Type: TYPE-AAA",
            "nr:CustomPropertyElement": "Vender specific Property"
          }
        },
        {
          "DataChannelID": {
            "LocalID": "/Naming_Rule/MainEngine/AirCooler1/CoolingFreshWater/Outlet/Temp/Alert",
            "ShortID": "0011",
            "NameObject": {
              "NamingRule": "Naming_Rule",
              "nr: CustomNameObject": "Vender specific NameObject"
            }
          },
          "Property": {
            "DataChannelType": {
              "Type": "Alert"
            },
            "Format": {
              "Type": "String",
              "Restriction": {
                "Enumeration": [
                  "High",
                  "Low",
                  "Normal"
                ]
              }
            },
            "QualityCoding": "OPC_QUALITY",
            "Name": "M/E #1 Air Cooler CFW OUT Temp Status ",
            "Remarks": "Location: ECR, Manufacturer: AAA Company, Type : TYPE-AAA",
            "nr: CustomPropertyElement": "Vender specific Property"
          }
        },
        {
          "DataChannelID": {
            "LocalID": "/Naming_Rule/MainEngine/AirCooler1/CoolingFreshWater/Outlet/Press/Alert",
            "ShortID": "0021",
            "NameObject": {
              "NamingRule": "Naming_Rule",
              "nr: CustomNameObject": "Vender specific NameObject"
            }
          },
          "Property": {
            "DataChannelType": {
              "Type": "Alert"
            },
            "Format": {
              "Type": "String",
              "Restriction": {
                "Enumeration": [
                  "High",
                  "Low",
                  "Normal"
                ]
              }
            },
            "QualityCoding": "OPC_QUALITY",
            "Name": "M/E #1 Air Cooler CFW OUT Press Status",
            "Remarks": "Location: ECR, Manufacturer: AAA Company, Type : TYPE-AAA",
            "nr: CustomPropertyElement": "Vender specific Property"
          }
        }
      ]
    }
  }
}
```

## Time Series Data
Example of Time Series Data schema in JSON.
```json
{
  "Package": {
    "Header": {
      "ShipID": "IMO1234567",
      "TimeSpan": {
        "Start": "2016-01-01T12:00:00Z",
        "End": "2016-01-03T12:00:00Z"
      },
      "DateCreated": "2016-01-03T12:00:00Z",
      "DateModified": "2016-01-03T12:00:00Z",
      "Author": "Shipboard data server",
      "SystemConfiguration": [{
        "ID": "SystemConfiguration.xml",
        "TimeStamp": "2016-01-01T00:00:00Z"
      }, {
        "ID": "SystemConfiguration.xml",
        "TimeStamp": "2016-01-03T00:00:00Z"
      }]
    },
    "TimeSeriesData": [{
      "DataConfigurationReference": {
        "ID": "DataChannelList.xml",
        "TimeStamp": "2016-01-01T00:00:00Z"
      },
      "TabularData": [{
        "NumberOfDataSet": "2",
        "NumberOfDataChannel": "2",
        "DataChannelID": ["0010", "0020"],
        "DataSet": [{
          "TimeStamp": "2016-01-01T12:00:00Z",
          "Value": ["100.0", "200.0"],
          "Quality": ["0", "0"]
        }, {
          "TimeStamp": "2016-01-02T12:00:00Z",
          "Value": ["100.5", "205.0"],
          "Quality": ["0", "0"]
        }]
      }, {
        "NumberOfDataSet": "3",
        "NumberOfDataChannel": "1",
        "DataChannelID": ["0110"],
        "DataSet": [{
          "TimeStamp": "2016-01-01T12:00:00Z",
          "Value": ["100.0"],
          "Quality": ["0"]
        }, {
          "TimeStamp": "2016-01-02T00:00:00Z",
          "Value": ["100.2"],
          "Quality": ["0"]
        }, {
          "TimeStamp": "2016-01-02T12:00:00Z",
          "Value": ["100.3"],
          "Quality": ["0"]
        }]
      }],
      "EventData": {
        "NumberOfDataSet": "3",
        "DataSet": [{
          "TimeStamp": "2016-01-01T12:00:01Z",
          "DataChannelID": "0011",
          "Value": "HIGH",
          "Quality": ["0"]
        }, {
          "TimeStamp": "2016-01-03T12:00:01Z",
          "DataChannelID": "0021",
          "Value": "HIGH",
          "Quality": ["0"]

        }, {
          "TimeStamp": "2016-01-01T12:00:023Z",
          "DataChannelID": "0011",
          "Value": "NORMAL",
          "Quality": ["0"]
        }]
      }
    }, {
      "DataConfigurationReference": {
        "ID": "DataChannelList.xml",
        "TimeStamp": "2016-01-03T00:00:00Z"
      },
      "TabularData": [{
        "NumberOfDataSet": "1",
        "NumberOfDataChannel": "2",
        "DataChannelID": ["0010", "0020"],
        "DataSet": [{
          "TimeStamp": "2016-01-03T12:00:00Z",
          "Value": ["101.0", "210.0"],
          "Quality": ["0", "0"]
        }]
      }, {
        "NumberOfDataSet": "2",
        "NumberOfDataChannel": "1",
        "DataChannelID": ["0110"],
        "DataSet": [{
          "TimeStamp": "2016-01-03T00:00:00Z",
          "Value": ["100.8"],
          "Quality": ["0", "0"]
        }, {
          "TimeStamp": "2016-01-03T12:00:00Z",
          "Value": ["101.0"],
          "Quality": ["0", "0"]
        }]
      }]
    }]
  }
}
```

## Comments

A universal ID can be assembled by composing an URL with the ID pieces: `[protocol] "//" domain ShipID LocalID`. `LocalID` is generated according to a naming rule. The provided examples are DNV GL-VIS and JSMEA MAC. `SystemConfiguration` is a reference to the system configuration such as OS, RDBMS.

Do not take these templates for normative, refer to the official ISO document instead. Note also that there is one inconsistency. The second `DataChannelID` in the data channel list has a `LocalID` that suggests it measures the outlet pressure, but the remaining of the properties describe it as if it measuring a temperature.

Previous: [[ISO-19848]] - Next: [[Dashboard]]