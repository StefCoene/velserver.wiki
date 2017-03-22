   Frame label="Verwarming" {
      Switch   item=HeaterMode_31 mappings=[2=Day, 3=Night]
      Setpoint item=HeaterTemperature_31 step=0.5 minValue=15 maxValue=30
      Text     item=Temperature_31
      Text     item=Relay_23_02
   }
