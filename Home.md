This is an example of a simple digital twin toy boat. The digital twin tracks the boat motion with a web camera to discover its position in 3 degrees of freedom, heave, surge and pitch. Once the positions are extracted, they can be used to reproduce the motion in real-time in a simulation environment and other applications.

The digital twin is based on open standards that ensure a wide compatibility with a wide range of devices and aiming to support systematic development of digital twins for complex maritime applications.

### References
Standards
* https://www.khronos.org/gltf/
* https://www.iso.org/standard/66406.html

Motion tracking
* https://docs.opencv.org/master/dd/d00/tutorial_js_video_display.html
* https://docs.opencv.org/3.4/df/def/tutorial_js_meanshift.html

Water shader visualization
* https://github.com/jbouny/ocean

Motion tracking is not at a regular interval.

GLTF is not linked to ISO automatically. It could be if there are very formalized rules that can be processed algorithmically.

Calibration is not formalized.

Example of Data Channel List schema in JSON.
```json
{
  "Package": {
    "Header": {
      "ShipID": "IM01234567",
      "DataChannelListID": {
        "ID": "DataChannelList. xml",
        "TimeStamp": "2016-01-01T00:00:00Z"
      },
      "Author": "Author 1",
      "DateCreated": "2015-12-01T00:00:00Z",
      "nr:CustomHeaderElement": "Vender specific headers"
    },
  "DataChannelList": {
      "DataChannel": [{
        "DataChannelID": {
          "LocalID": "/Naming_Rule/ME/Air Cooler 1/CFW/OUT/Temp",
          "ShortID": "0010",
          "NameObject": {
            "NamingRule": "Naming_Rule",
            "nr:CustomNameObject": "Vender specific NameObject"
          }
        },
        "Property": {
          "DataChannel Type": {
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
            "UnitSymbol": "C",
            "QuantityName": "Temperature"
          },
          "Name": "M/E #1 Air Cooler CFW OUT Temp",
          "Remarks": " Location: ECR, Manufacturer: AAA Company, Type: TYPE-AAA",
          "nr:CustomProperty Element": "Vender specific Property"
        }
      }, {
        "DataChannelID": {
          "LocalID": "/Naming_Rule/ME/Air Cooler 1/CFW/Out/Press",
          "ShortID": "0020",
          "NameObject": {
            "NamingRule": "Naming_Rule",
            "nr:CustomNameObject": "Vender specific NameObject"
          }
        },
        "Property": {
          "DataChannel Type": {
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
          "Name": " M/E #1 Air Cooler CFW OUT Average Temp",
          "Remarks": " Location: ECR, Manufacturer: AAA Company, Type: TYPE-AAA",
          "nr:CustomPropertyElement": "Vender specific Propert"
        }
      }, {
        "DataChannelID": {
          "LocalID": "/Naming Rule/ME/Air Cooler1/CFW/Out/Temp/Alarm",
          "ShortID": "0011",
          "NameObject": {
            "NamingRule": "Naming_Rule",
            "nr: CustomNameObject": "Vender specific NameObject"
          }
        },
        "Property": {
          "DataChannel Type": {
            "Type": "Alarm"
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
          "Name": " M/E #1 Air Cooler CFW OUT Temp Status ",
          "Remarks": " Location: ECR, Manufacturer: AAA Company, Type : TYPE-AAA",
          "nr: CustomPropertyElement": "Vender specific Property"
        }
      }]
    }
  }
}
```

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
        "ID": "SystemConfiguration",
        "TimeStamp": "2016-01-03T00:00:00Z"
      }]
    },
    "TimeSeriesData": [{
      "DataConfigurationReference": {
        "ID": "DataChannelList.xml",
        "TimeStamp": "2016-01-03T00:00:00Z"
      },
      "TabularData": [{
        "NumberOfDataSet": "2",
        "NumberOfDataChannel": "2",
        "DataChannelID": ["X", "Time"],
        "DataSet": [{
          "TimeStamp": "2016-01-03T00:00:00Z",
          "Value": ["100", "200"]
        }, {
          "TimeStamp": "2016-01-03T12:00:00Z",
          "Value": ["100", "200"]
        }, {
          "TimeStamp": "2016-01-04T00:00:00Z",
          "Value": ["100", "200"]
        }]
      }, {
        "NumberOfDataSet": "3",
        "NumberOfDataChannel": "1",
        "DataChannelID": ["0110"],
        "DataSet": [{
          "TimeStamp": "2016-01-03T00:00:00Z",
          "Value": ["100"]
        }, {
          "TimeStamp": "2016-01-03T06:00:00Z",
          "Value": ["150"]
        }, {
          "TimeStamp": "2016-01-03T12:00:00Z",
          "Value": ["200"]
        }]
      }],
      "EventData": {
        "NumberOfDataSet": "3",
        "DataSet": [{
          "TimeStamp": "2016-01-03T00:00:00Z",
          "DataChannelID": "0011",
          "Value": "HIGH"
        }, {
          "TimeStamp": "2016-01-03T12:00:00Z",
          "DataChannelID": "0021",
          "Value": "HIGH"
        }, {
          "TimeStamp": "2016-01-04T00:00:00Z",
          "DataChannelID": "0011",
          "Value": "NORMAL"
        }]
      }
    }, {
      "DataConfigurationReference": {
        "ID": "DataChannelList.xml",
        "TimeStamp": "2016-01-04T00:00:00Z"
      },
      "TabularData": [{
        "NumberOfDataSet": "1",
        "NumberOfDataChannel": "2",
        "DataChannelID": ["0010", "0020"],
        "DataSet": [{
          "TimeStamp": "2016-01-04T00:00:00Z",
          "Value": ["101", "210"]
        }]
      }, {
        "NumberOfDataSet": "2",
        "NumberOfDataChannel": "1",
        "DataChannelID": ["0110"],
        "DataSet": [{
          "TimeStamp": "2016-01-04T00:00:00Z",
          "Value": ["100.8"]
        }, {
          "TimeStamp": "2016-01-04T00:00:00Z",
          "Value": ["101.0"]
        }]
      }]
    }]
  }
}
```

Notes

SystemConfiguration - Reference to the system configuration such as OS, RDBMS.