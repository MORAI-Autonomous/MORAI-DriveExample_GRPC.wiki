# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [morai/common/enum.proto](#morai_common_enum-proto)
    - [ObjectType](#morai_sim_api-ObjectType)
    - [StatusCode](#morai_sim_api-StatusCode)
  
- [morai/common/object_identifier.proto](#morai_common_object_identifier-proto)
    - [ObjectIdentifier](#morai_sim_api-ObjectIdentifier)
  
- [morai/common/object_info.proto](#morai_common_object_info-proto)
    - [ObjectInfo](#morai_sim_api-ObjectInfo)
    - [ObjectInfos](#morai_sim_api-ObjectInfos)
  
- [morai/common/resource_identifier.proto](#morai_common_resource_identifier-proto)
    - [ResourceIdentifier](#morai_sim_api-ResourceIdentifier)
  
- [morai/common/result.proto](#morai_common_result-proto)
    - [Result](#morai_sim_api-Result)
    - [Results](#morai_sim_api-Results)
  
- [morai/common/type.proto](#morai_common_type-proto)
    - [BoolValue](#morai_sim_api-BoolValue)
    - [BoundingBox](#morai_sim_api-BoundingBox)
    - [DoubleValue](#morai_sim_api-DoubleValue)
    - [Empty](#morai_sim_api-Empty)
    - [FloatValue](#morai_sim_api-FloatValue)
    - [Int32List](#morai_sim_api-Int32List)
    - [Int32Value](#morai_sim_api-Int32Value)
    - [Int64Value](#morai_sim_api-Int64Value)
    - [Point](#morai_sim_api-Point)
    - [StringList](#morai_sim_api-StringList)
    - [StringValue](#morai_sim_api-StringValue)
    - [Transform](#morai_sim_api-Transform)
    - [Uint32Value](#morai_sim_api-Uint32Value)
    - [Uint64Value](#morai_sim_api-Uint64Value)
    - [UintColor](#morai_sim_api-UintColor)
    - [Vector3](#morai_sim_api-Vector3)
  
- [morai/actor/actor.proto](#morai_actor_actor-proto)
    - [Actor](#morai_sim_api-actor-Actor)
  
- [morai/actor/actor_control.proto](#morai_actor_actor_control-proto)
    - [ObstacleCtrlCmd](#morai_sim_api-actor-ObstacleCtrlCmd)
    - [PedestrianCtrlCmd](#morai_sim_api-actor-PedestrianCtrlCmd)
    - [VehicleCtrlCmd](#morai_sim_api-actor-VehicleCtrlCmd)
  
- [morai/actor/actor_enum.proto](#morai_actor_actor_enum-proto)
    - [AnimationObjectType](#morai_sim_api-actor-AnimationObjectType)
    - [DisturbanceLocation](#morai_sim_api-actor-DisturbanceLocation)
    - [DisturbanceType](#morai_sim_api-actor-DisturbanceType)
    - [EgoCruiseType](#morai_sim_api-actor-EgoCruiseType)
    - [GearMode](#morai_sim_api-actor-GearMode)
    - [LongCmdType](#morai_sim_api-actor-LongCmdType)
    - [NetworkCommType](#morai_sim_api-actor-NetworkCommType)
    - [NetworkConnetType](#morai_sim_api-actor-NetworkConnetType)
    - [NetworkItemType](#morai_sim_api-actor-NetworkItemType)
    - [ObjectControlModeType](#morai_sim_api-actor-ObjectControlModeType)
    - [PUBSUB_TYPE](#morai_sim_api-actor-PUBSUB_TYPE)
    - [PathOffsetType](#morai_sim_api-actor-PathOffsetType)
    - [VehicleClass](#morai_sim_api-actor-VehicleClass)
    - [VehicleControlMode](#morai_sim_api-actor-VehicleControlMode)
    - [VehicleFaultClass](#morai_sim_api-actor-VehicleFaultClass)
    - [VehicleFaultLocation](#morai_sim_api-actor-VehicleFaultLocation)
    - [VehicleFaultSubclass](#morai_sim_api-actor-VehicleFaultSubclass)
    - [VehicleFaultType](#morai_sim_api-actor-VehicleFaultType)
    - [VehicleLimiterType](#morai_sim_api-actor-VehicleLimiterType)
    - [VehicleTurnSignal](#morai_sim_api-actor-VehicleTurnSignal)
  
- [morai/actor/actor_get.proto](#morai_actor_actor_get-proto)
    - [ActorState](#morai_sim_api-actor-ActorState)
    - [ActorStates](#morai_sim_api-actor-ActorStates)
    - [CurVehicleControlMode](#morai_sim_api-actor-CurVehicleControlMode)
    - [DynamicsLevel](#morai_sim_api-actor-DynamicsLevel)
    - [GetAllActorsFilter](#morai_sim_api-actor-GetAllActorsFilter)
    - [VehicleSpec](#morai_sim_api-actor-VehicleSpec)
    - [VehicleState](#morai_sim_api-actor-VehicleState)
  
- [morai/actor/actor_network.proto](#morai_actor_actor_network-proto)
    - [NetworkIpSetting](#morai_sim_api-actor-NetworkIpSetting)
    - [NetworkItem](#morai_sim_api-actor-NetworkItem)
    - [NetworkProtocolItem](#morai_sim_api-actor-NetworkProtocolItem)
    - [NetworkProtocolSetting](#morai_sim_api-actor-NetworkProtocolSetting)
  
- [morai/actor/actor_set.proto](#morai_actor_actor_set-proto)
    - [ActorScale](#morai_sim_api-actor-ActorScale)
    - [AnimationParam](#morai_sim_api-actor-AnimationParam)
    - [EgoCruiseControl](#morai_sim_api-actor-EgoCruiseControl)
    - [EgoSetting](#morai_sim_api-actor-EgoSetting)
    - [EnableActor](#morai_sim_api-actor-EnableActor)
    - [FaultInjectionCtrl](#morai_sim_api-actor-FaultInjectionCtrl)
    - [FaultInjectionSensor](#morai_sim_api-actor-FaultInjectionSensor)
    - [FaultInjectionTire](#morai_sim_api-actor-FaultInjectionTire)
    - [NetworkConfig](#morai_sim_api-actor-NetworkConfig)
    - [PedestrianWaypointInfo](#morai_sim_api-actor-PedestrianWaypointInfo)
    - [SetTransformParam](#morai_sim_api-actor-SetTransformParam)
    - [SetVelocityParam](#morai_sim_api-actor-SetVelocityParam)
    - [TrainSignalLightInfo](#morai_sim_api-actor-TrainSignalLightInfo)
    - [VehicleControlModeParam](#morai_sim_api-actor-VehicleControlModeParam)
    - [VehicleDestination](#morai_sim_api-actor-VehicleDestination)
    - [VehicleDisturbance](#morai_sim_api-actor-VehicleDisturbance)
    - [VehicleDynamicsMass](#morai_sim_api-actor-VehicleDynamicsMass)
    - [VehicleDynamicsSpeedLimit](#morai_sim_api-actor-VehicleDynamicsSpeedLimit)
    - [VehicleDynamicsSteer](#morai_sim_api-actor-VehicleDynamicsSteer)
    - [VehicleFaultInjection](#morai_sim_api-actor-VehicleFaultInjection)
    - [VehicleGear](#morai_sim_api-actor-VehicleGear)
    - [VehicleLimiter](#morai_sim_api-actor-VehicleLimiter)
    - [VehiclePathOffset](#morai_sim_api-actor-VehiclePathOffset)
    - [VehicleRoute](#morai_sim_api-actor-VehicleRoute)
    - [VehicleSteer](#morai_sim_api-actor-VehicleSteer)
    - [VehicleTailLight](#morai_sim_api-actor-VehicleTailLight)
  
- [morai/actor/actor_spawn.proto](#morai_actor_actor_spawn-proto)
    - [ActorSpawnInfo](#morai_sim_api-actor-ActorSpawnInfo)
    - [ObstacleSpawnParam](#morai_sim_api-actor-ObstacleSpawnParam)
    - [PedestrianSpawnParam](#morai_sim_api-actor-PedestrianSpawnParam)
    - [PedestrianWaypoint](#morai_sim_api-actor-PedestrianWaypoint)
    - [PedestrianWaypoints](#morai_sim_api-actor-PedestrianWaypoints)
    - [VehicleSpawnParam](#morai_sim_api-actor-VehicleSpawnParam)
  
- [morai/environment/env_visibility.proto](#morai_environment_env_visibility-proto)
    - [EnvVisibility](#morai_sim_api-environment-EnvVisibility)
  
- [morai/environment/environment.proto](#morai_environment_environment-proto)
    - [Environment](#morai_sim_api-environment-Environment)
  
- [morai/environment/environment_enum.proto](#morai_environment_environment_enum-proto)
    - [EnvVisibilityType](#morai_sim_api-environment-EnvVisibilityType)
    - [SeasonType](#morai_sim_api-environment-SeasonType)
    - [WeatherType](#morai_sim_api-environment-WeatherType)
  
- [morai/environment/season.proto](#morai_environment_season-proto)
    - [Season](#morai_sim_api-environment-Season)
  
- [morai/environment/time.proto](#morai_environment_time-proto)
    - [SimulationTime](#morai_sim_api-environment-SimulationTime)
  
- [morai/environment/weather.proto](#morai_environment_weather-proto)
    - [Weather](#morai_sim_api-environment-Weather)
  
- [morai/infrastructure/infrastructure.proto](#morai_infrastructure_infrastructure-proto)
    - [Infrastructure](#morai_sim_api-infrastructure-Infrastructure)
  
- [morai/infrastructure/infrastructure_enum.proto](#morai_infrastructure_infrastructure_enum-proto)
    - [GetTrafficLightInfoType](#morai_sim_api-infrastructure-GetTrafficLightInfoType)
    - [TrafficLightColor](#morai_sim_api-infrastructure-TrafficLightColor)
  
- [morai/infrastructure/intersection.proto](#morai_infrastructure_intersection-proto)
    - [IntersectionPhase](#morai_sim_api-infrastructure-IntersectionPhase)
    - [IntersectionSchedule](#morai_sim_api-infrastructure-IntersectionSchedule)
    - [IntersectionState](#morai_sim_api-infrastructure-IntersectionState)
  
- [morai/infrastructure/traffic_light.proto](#morai_infrastructure_traffic_light-proto)
    - [GetTrafficLightInfoParam](#morai_sim_api-infrastructure-GetTrafficLightInfoParam)
    - [TrafficLightInfo](#morai_sim_api-infrastructure-TrafficLightInfo)
    - [TrafficLightInfoList](#morai_sim_api-infrastructure-TrafficLightInfoList)
    - [TrafficLightSchedule](#morai_sim_api-infrastructure-TrafficLightSchedule)
    - [TrafficLightSchedule.Pedestrian](#morai_sim_api-infrastructure-TrafficLightSchedule-Pedestrian)
    - [TrafficLightSchedule.Vehicle](#morai_sim_api-infrastructure-TrafficLightSchedule-Vehicle)
    - [TrafficLightSchedule.Yellow](#morai_sim_api-infrastructure-TrafficLightSchedule-Yellow)
    - [TrafficLightStateParam](#morai_sim_api-infrastructure-TrafficLightStateParam)
  
- [morai/map/get_neighbor_link_param.proto](#morai_map_get_neighbor_link_param-proto)
    - [GetNeighborLinkParam](#morai_sim_api-map-GetNeighborLinkParam)
  
- [morai/map/link_info.proto](#morai_map_link_info-proto)
    - [LinkInfo](#morai_sim_api-map-LinkInfo)
  
- [morai/map/map.proto](#morai_map_map-proto)
    - [Map](#morai_sim_api-map-Map)
  
- [morai/map/map_enum.proto](#morai_map_map_enum-proto)
    - [NeighborLinkType](#morai_sim_api-map-NeighborLinkType)
  
- [morai/map/mgeo_data.proto](#morai_map_mgeo_data-proto)
    - [MGeoData](#morai_sim_api-map-MGeoData)
    - [MGeoObject](#morai_sim_api-map-MGeoObject)
  
- [morai/scenario/scenario.proto](#morai_scenario_scenario-proto)
    - [Scenario](#morai_sim_api-scenario-Scenario)
  
- [morai/scenario/scenario_enum.proto](#morai_scenario_scenario_enum-proto)
    - [DrivingParamType](#morai_sim_api-scenario-DrivingParamType)
    - [LatBiasMode](#morai_sim_api-scenario-LatBiasMode)
    - [LengthType](#morai_sim_api-scenario-LengthType)
    - [PedestrianBehavior](#morai_sim_api-scenario-PedestrianBehavior)
    - [SpawnPointType](#morai_sim_api-scenario-SpawnPointType)
    - [VelocityType](#morai_sim_api-scenario-VelocityType)
  
- [morai/scenario/scenario_object.proto](#morai_scenario_scenario_object-proto)
    - [CreateFrictionControlAreaParam](#morai_sim_api-scenario-CreateFrictionControlAreaParam)
  
- [morai/scenario/spawn_point.proto](#morai_scenario_spawn_point-proto)
    - [CreatePedestrianSpawnPointParam](#morai_sim_api-scenario-CreatePedestrianSpawnPointParam)
    - [CreateVehicleSpawnPointParam](#morai_sim_api-scenario-CreateVehicleSpawnPointParam)
    - [EnableSpawnPointParam](#morai_sim_api-scenario-EnableSpawnPointParam)
    - [PedestrianDestinationPoint](#morai_sim_api-scenario-PedestrianDestinationPoint)
    - [PedestrianSpawnPointConfig](#morai_sim_api-scenario-PedestrianSpawnPointConfig)
    - [SpawnPointInfo](#morai_sim_api-scenario-SpawnPointInfo)
    - [VehicleSpawnPointConfig](#morai_sim_api-scenario-VehicleSpawnPointConfig)
  
- [morai/sensor/add_sensor_param.proto](#morai_sensor_add_sensor_param-proto)
    - [AddSensorParam](#morai_sim_api-sensor-AddSensorParam)
    - [AddSensorParamList](#morai_sim_api-sensor-AddSensorParamList)
  
- [morai/sensor/sensor.proto](#morai_sensor_sensor-proto)
    - [Sensor](#morai_sim_api-sensor-Sensor)
  
- [morai/sensor/sensor_data.proto](#morai_sensor_sensor_data-proto)
    - [GroundTruth](#morai_sim_api-sensor-GroundTruth)
    - [ObjectStatus](#morai_sim_api-sensor-ObjectStatus)
    - [SensorData](#morai_sim_api-sensor-SensorData)
  
- [morai/sensor/sensor_data_save_config.proto](#morai_sensor_sensor_data_save_config-proto)
    - [SensorDataSaveConfig](#morai_sim_api-sensor-SensorDataSaveConfig)
  
- [morai/sensor/sensor_enum.proto](#morai_sensor_sensor_enum-proto)
    - [GTObstacleObjType](#morai_sim_api-sensor-GTObstacleObjType)
    - [GTShapeType](#morai_sim_api-sensor-GTShapeType)
    - [SensorType](#morai_sim_api-sensor-SensorType)
  
- [morai/sensor/sensor_info.proto](#morai_sensor_sensor_info-proto)
    - [SensorInfo](#morai_sim_api-sensor-SensorInfo)
    - [SensorInfos](#morai_sim_api-sensor-SensorInfos)
  
- [morai/sensor/sensor_settings.proto](#morai_sensor_sensor_settings-proto)
    - [GTConeSetting](#morai_sim_api-sensor-GTConeSetting)
    - [GTCylinderSetting](#morai_sim_api-sensor-GTCylinderSetting)
    - [GroundTruthSensorSetting](#morai_sim_api-sensor-GroundTruthSensorSetting)
    - [SensorCaptureModeParam](#morai_sim_api-sensor-SensorCaptureModeParam)
    - [SensorSetting](#morai_sim_api-sensor-SensorSetting)
    - [SensorSettingList](#morai_sim_api-sensor-SensorSettingList)
  
- [morai/simulation/resim.proto](#morai_simulation_resim-proto)
    - [ResimRecordParam](#morai_sim_api-simulation-ResimRecordParam)
    - [ResimRecordStatusParam](#morai_sim_api-simulation-ResimRecordStatusParam)
    - [ResimReplayInitParam](#morai_sim_api-simulation-ResimReplayInitParam)
    - [ResimReplayParam](#morai_sim_api-simulation-ResimReplayParam)
    - [ResimReplayRangeParam](#morai_sim_api-simulation-ResimReplayRangeParam)
    - [ResimReplayStatusParam](#morai_sim_api-simulation-ResimReplayStatusParam)
  
- [morai/simulation/simulation.proto](#morai_simulation_simulation-proto)
    - [Simulation](#morai_sim_api-simulation-Simulation)
  
- [morai/simulation/simulation_enum.proto](#morai_simulation_simulation_enum-proto)
    - [ResimRecordStatusType](#morai_sim_api-simulation-ResimRecordStatusType)
    - [ResimReplayStatusType](#morai_sim_api-simulation-ResimReplayStatusType)
    - [SimulationModeType](#morai_sim_api-simulation-SimulationModeType)
    - [SyncModeType](#morai_sim_api-simulation-SyncModeType)
  
- [morai/simulation/start_param.proto](#morai_simulation_start_param-proto)
    - [MapAndVehicle](#morai_sim_api-simulation-MapAndVehicle)
    - [SendMessageParam](#morai_sim_api-simulation-SendMessageParam)
    - [SimulationModeParam](#morai_sim_api-simulation-SimulationModeParam)
    - [SimulationSettings](#morai_sim_api-simulation-SimulationSettings)
    - [StartParam](#morai_sim_api-simulation-StartParam)
  
- [morai/simulation/sync_mode.proto](#morai_simulation_sync_mode-proto)
    - [SyncMode](#morai_sim_api-simulation-SyncMode)
    - [SyncTimestamp](#morai_sim_api-simulation-SyncTimestamp)
  
- [morai/simulator/available_object.proto](#morai_simulator_available_object-proto)
    - [AvailableObject](#morai_sim_api-simualtor-AvailableObject)
  
- [morai/simulator/category_obstacles.proto](#morai_simulator_category_obstacles-proto)
    - [CategoryObstacles](#morai_sim_api-simualtor-CategoryObstacles)
  
- [morai/simulator/rendering.proto](#morai_simulator_rendering-proto)
    - [RenderingMode](#morai_sim_api-simualtor-RenderingMode)
    - [WindowSize](#morai_sim_api-simualtor-WindowSize)
  
- [morai/simulator/simulator.proto](#morai_simulator_simulator-proto)
    - [Simulator](#morai_sim_api-simualtor-Simulator)
  
- [morai/util/raycast.proto](#morai_util_raycast-proto)
    - [RaycastParam](#morai_sim_api-util-RaycastParam)
  
- [morai/util/util.proto](#morai_util_util-proto)
    - [Util](#morai_sim_api-util-Util)
  
- [Scalar Value Types](#scalar-value-types)



<a name="morai_common_enum-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/common/enum.proto


 


<a name="morai_sim_api-ObjectType"></a>

### ObjectType


| Name | Number | Description |
| ---- | ------ | ----------- |
| OBJECT_TYPE_UNSPECIFIED | 0 |  |
| OBJECT_TYPE_VEHICLE | 1 |  |
| OBJECT_TYPE_PEDESTRIAN | 2 |  |
| OBJECT_TYPE_OBSTACLE | 3 |  |
| OBJECT_TYPE_SPAWN_POINT | 4 |  |



<a name="morai_sim_api-StatusCode"></a>

### StatusCode


| Name | Number | Description |
| ---- | ------ | ----------- |
| STATUS_CODE_UNKNOWN_FAILURE | 0 | MORAI SIM side에서 실패 |
| STATUS_CODE_SUCCESS | 1 | rpc 호출 성공 |


 

 

 



<a name="morai_common_object_identifier-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/common/object_identifier.proto



<a name="morai_sim_api-ObjectIdentifier"></a>

### ObjectIdentifier
시뮬레이션 오브젝트를 식별하기 위한 유일한 아이디


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [string](#string) |  |  |





 

 

 

 



<a name="morai_common_object_info-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/common/object_info.proto



<a name="morai_sim_api-ObjectInfo"></a>

### ObjectInfo
Object의 정보를 담는 메시지


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [ObjectIdentifier](#morai_sim_api-ObjectIdentifier) |  | Object의 아이디 |
| object_type | [ObjectType](#morai_sim_api-ObjectType) |  | Object 종류 |
| client_key | [string](#string) |  | 클라이언트가 발행하는 Key로 임의의 문자열을 입력하면 됨 |






<a name="morai_sim_api-ObjectInfos"></a>

### ObjectInfos



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| values | [ObjectInfo](#morai_sim_api-ObjectInfo) | repeated |  |





 

 

 

 



<a name="morai_common_resource_identifier-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/common/resource_identifier.proto



<a name="morai_sim_api-ResourceIdentifier"></a>

### ResourceIdentifier
리소스를 식별하기 위한 유일한 아이디


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [string](#string) |  |  |





 

 

 

 



<a name="morai_common_result-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/common/result.proto



<a name="morai_sim_api-Result"></a>

### Result



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| status | [StatusCode](#morai_sim_api-StatusCode) |  | rpc 호출 결과 |
| description | [string](#string) |  | rpc 호출 결과에 의한 메시지 |
| custom_message | [string](#string) |  | 추가 메시지 |






<a name="morai_sim_api-Results"></a>

### Results



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| results | [Result](#morai_sim_api-Result) | repeated |  |





 

 

 

 



<a name="morai_common_type-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/common/type.proto



<a name="morai_sim_api-BoolValue"></a>

### BoolValue



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [bool](#bool) |  |  |






<a name="morai_sim_api-BoundingBox"></a>

### BoundingBox



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| extent | [Vector3](#morai_sim_api-Vector3) |  |  |
| location | [Vector3](#morai_sim_api-Vector3) |  |  |
| rotation | [Vector3](#morai_sim_api-Vector3) |  |  |






<a name="morai_sim_api-DoubleValue"></a>

### DoubleValue



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [double](#double) |  |  |






<a name="morai_sim_api-Empty"></a>

### Empty







<a name="morai_sim_api-FloatValue"></a>

### FloatValue



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [float](#float) |  |  |






<a name="morai_sim_api-Int32List"></a>

### Int32List



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| values | [int32](#int32) | repeated |  |






<a name="morai_sim_api-Int32Value"></a>

### Int32Value



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [int32](#int32) |  |  |






<a name="morai_sim_api-Int64Value"></a>

### Int64Value



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [int64](#int64) |  |  |






<a name="morai_sim_api-Point"></a>

### Point



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| x | [double](#double) |  |  |
| y | [double](#double) |  |  |
| z | [double](#double) |  |  |






<a name="morai_sim_api-StringList"></a>

### StringList



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| values | [string](#string) | repeated |  |






<a name="morai_sim_api-StringValue"></a>

### StringValue



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [string](#string) |  |  |






<a name="morai_sim_api-Transform"></a>

### Transform



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| location | [Vector3](#morai_sim_api-Vector3) |  | ENU 좌표계를 사용 |
| rotation | [Vector3](#morai_sim_api-Vector3) |  | x : Roll y : Pitch z : Yaw CCW이며 동쪽이 0도 |






<a name="morai_sim_api-Uint32Value"></a>

### Uint32Value



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [uint32](#uint32) |  |  |






<a name="morai_sim_api-Uint64Value"></a>

### Uint64Value



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [uint64](#uint64) |  |  |






<a name="morai_sim_api-UintColor"></a>

### UintColor



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| r | [uint32](#uint32) |  |  |
| g | [uint32](#uint32) |  |  |
| b | [uint32](#uint32) |  |  |
| a | [uint32](#uint32) |  |  |






<a name="morai_sim_api-Vector3"></a>

### Vector3



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| x | [double](#double) |  |  |
| y | [double](#double) |  |  |
| z | [double](#double) |  |  |





 

 

 

 



<a name="morai_actor_actor-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/actor/actor.proto


 

 

 


<a name="morai_sim_api-actor-Actor"></a>

### Actor
Actor (차량, 보행자, 장애물) 관련 서비스

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| SpawnVehicle | [VehicleSpawnParam](#morai_sim_api-actor-VehicleSpawnParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량 스폰 |
| SpawnPedestrian | [PedestrianSpawnParam](#morai_sim_api-actor-PedestrianSpawnParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | 보행자 스폰 |
| SpawnObstacle | [ObstacleSpawnParam](#morai_sim_api-actor-ObstacleSpawnParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | 장애물 스폰 |
| DestroyActor | [.morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) | [.morai_sim_api.Result](#morai_sim_api-Result) | 선택한 Actor 제거 |
| DestroyAllActors | [.morai_sim_api.StringValue](#morai_sim_api-StringValue) | [.morai_sim_api.Result](#morai_sim_api-Result) | 모든 Actor 제거 Client key를 넣으면 해당 key로 관리하는 actor만, 비어있는 문자열을 넣으면 모든 actor를 제거한다. |
| ControlVehicle | [VehicleCtrlCmd](#morai_sim_api-actor-VehicleCtrlCmd) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량 제어 |
| ControlPedestrian | [PedestrianCtrlCmd](#morai_sim_api-actor-PedestrianCtrlCmd) | [.morai_sim_api.Result](#morai_sim_api-Result) | 보행자 제어 |
| ControlObstacle | [ObstacleCtrlCmd](#morai_sim_api-actor-ObstacleCtrlCmd) | [.morai_sim_api.Result](#morai_sim_api-Result) | 오브젝트 제어 |
| GetActorState | [.morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) | [ActorState](#morai_sim_api-actor-ActorState) | 특정 Actor의 상태를 수신 |
| GetAllActorsState | [GetAllActorsFilter](#morai_sim_api-actor-GetAllActorsFilter) | [ActorStates](#morai_sim_api-actor-ActorStates) | 모든 Actor의 상태를 수신 |
| GetVehicleSpec | [.morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) | [VehicleSpec](#morai_sim_api-actor-VehicleSpec) | 차량 제원 |
| GetOptionName | [.morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) | [.morai_sim_api.StringValue](#morai_sim_api-StringValue) | 객체의 옵션명 반환 |
| GetVehicleNetworkSetting | [.morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) | [NetworkProtocolSetting](#morai_sim_api-actor-NetworkProtocolSetting) | 차량 네트워크 설정 조회 (단, 현재는 ROS 설정만 지원) |
| GetVehicleControlMode | [.morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) | [CurVehicleControlMode](#morai_sim_api-actor-CurVehicleControlMode) | 차량의 제어 모드 조회 |
| SetScale | [ActorScale](#morai_sim_api-actor-ActorScale) | [.morai_sim_api.Result](#morai_sim_api-Result) | Scale 설정 |
| SetTransform | [SetTransformParam](#morai_sim_api-actor-SetTransformParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Transform 설정 |
| SetObstacleAnimation | [AnimationParam](#morai_sim_api-actor-AnimationParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Animation On/Off |
| SetTrainSignalLight | [TrainSignalLightInfo](#morai_sim_api-actor-TrainSignalLightInfo) | [.morai_sim_api.Result](#morai_sim_api-Result) | 기차 신호등 설정 |
| SetPause | [EnableActor](#morai_sim_api-actor-EnableActor) | [.morai_sim_api.Result](#morai_sim_api-Result) | Pause/Resume |
| SetAI | [EnableActor](#morai_sim_api-actor-EnableActor) | [.morai_sim_api.Result](#morai_sim_api-Result) | AI On/Off |
| SetPhysics | [EnableActor](#morai_sim_api-actor-EnableActor) | [.morai_sim_api.Result](#morai_sim_api-Result) | Physics On/Off |
| SetVelocity | [SetVelocityParam](#morai_sim_api-actor-SetVelocityParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Set Velocity |
| SetVehicleLimiter | [VehicleLimiter](#morai_sim_api-actor-VehicleLimiter) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Limiter 설정 |
| SetVehicleDynamicsSteer | [VehicleDynamicsSteer](#morai_sim_api-actor-VehicleDynamicsSteer) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Dynamics steer 설정 |
| SetVehicleDynamicsSpeedLimit | [VehicleDynamicsSpeedLimit](#morai_sim_api-actor-VehicleDynamicsSpeedLimit) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Dynamics 최대 속도 설정 |
| SetVehicleDynamicsMass | [VehicleDynamicsMass](#morai_sim_api-actor-VehicleDynamicsMass) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Dynamics mass 설정 |
| SetVehiclePathOffset | [VehiclePathOffset](#morai_sim_api-actor-VehiclePathOffset) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Path offset 설정 |
| SetVehicleDisturbance | [VehicleDisturbance](#morai_sim_api-actor-VehicleDisturbance) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Disturbance 설정 |
| SetVehicleFaultInjection | [VehicleFaultInjection](#morai_sim_api-actor-VehicleFaultInjection) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Fault injection 설정 |
| SetVehicleRoute | [VehicleRoute](#morai_sim_api-actor-VehicleRoute) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Route 설정 |
| SetVehicleDestination | [VehicleDestination](#morai_sim_api-actor-VehicleDestination) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Destination 설정 |
| SetVehicleEgoCruise | [EgoCruiseControl](#morai_sim_api-actor-EgoCruiseControl) | [.morai_sim_api.Result](#morai_sim_api-Result) | Ego 차량의 Cruise 설정 |
| SetVehicleNetwork | [NetworkConfig](#morai_sim_api-actor-NetworkConfig) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Network 설정 (단, 현재는 ROS 설정만 지원) |
| SetVehicleSteer | [VehicleSteer](#morai_sim_api-actor-VehicleSteer) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 Steer 설정 |
| SetVehicleControlMode | [VehicleControlModeParam](#morai_sim_api-actor-VehicleControlModeParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 제어 모드 설정 |
| SetVehicleGear | [VehicleGear](#morai_sim_api-actor-VehicleGear) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 기어 설정 |
| SetVehicleTailLight | [VehicleTailLight](#morai_sim_api-actor-VehicleTailLight) | [.morai_sim_api.Result](#morai_sim_api-Result) | 차량의 후미등 설정 |
| SetPedestrianWaypoint | [PedestrianWaypointInfo](#morai_sim_api-actor-PedestrianWaypointInfo) | [.morai_sim_api.Result](#morai_sim_api-Result) | Spawn한 보행자의 이동 경로 설정 |

 



<a name="morai_actor_actor_control-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/actor/actor_control.proto



<a name="morai_sim_api-actor-ObstacleCtrlCmd"></a>

### ObstacleCtrlCmd
장애물 제어 명령


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  | 오브젝트 아이디 |
| mode | [ObjectControlModeType](#morai_sim_api-actor-ObjectControlModeType) |  | 0. default 1. waypoint 2. kinematics |
| frame | [uint32](#uint32) |  | sync mode일 때만 의미 있음. 명령이 실행될 frame 지정 |
| velocity_x | [double](#double) |  | 제어 명령 |
| velocity_y | [double](#double) |  |  |
| yaw_rate | [double](#double) |  |  |
| height | [double](#double) |  |  |






<a name="morai_sim_api-actor-PedestrianCtrlCmd"></a>

### PedestrianCtrlCmd
보행자 제어 명령


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  | 보행자 아이디 |
| direction | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | x : Roll y : Pitch z : Yaw CCW이며 동쪽이 0도 |
| speed | [float](#float) |  | 속도 (m/s) |






<a name="morai_sim_api-actor-VehicleCtrlCmd"></a>

### VehicleCtrlCmd
차량 제어 명령


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  | 차량 아이디 |
| long_cmd_type | [LongCmdType](#morai_sim_api-actor-LongCmdType) |  | 1: Throttle control, 2: Velocity control, 3: Acceleration control |
| throttle | [double](#double) |  | 차량의 가속 패달 값을 의미하며 0~1 범위를 가진다 |
| brake | [double](#double) |  | 차량의 브레이크 패달 값을 의미하며 0~1범위를 가진다 |
| steer | [double](#double) |  | 횡방향 제어 입력값, range : [-1,1], 원하는 스티어링 값(radian) / 최대 조향각 |
| velocity | [double](#double) |  | (Only active if CmdType == 2) |
| acceleration | [double](#double) |  | (Only active if CmdType == 3) |
| frame | [uint32](#uint32) |  | sync mode일 때만 의미 있음. 명령이 실행될 frame 지정 |





 

 

 

 



<a name="morai_actor_actor_enum-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/actor/actor_enum.proto


 


<a name="morai_sim_api-actor-AnimationObjectType"></a>

### AnimationObjectType


| Name | Number | Description |
| ---- | ------ | ----------- |
| ANIMATION_OBJECT_TYPE_UNSPECIFIED | 0 |  |
| ANIMATION_OBJECT_TYPE_CROSSING_GATE | 1 |  |



<a name="morai_sim_api-actor-DisturbanceLocation"></a>

### DisturbanceLocation


| Name | Number | Description |
| ---- | ------ | ----------- |
| DISTURBANCE_LOCATION_ACCEL | 0 | Accel 장애 |
| DISTURBANCE_LOCATION_BRAKE | 1 | Brake 장애 |
| DISTURBANCE_LOCATION_STEER | 2 | Steering 장애 |
| DISTURBANCE_LOCATION_HAND_BRAKE | 3 | Hand brake 장애 |



<a name="morai_sim_api-actor-DisturbanceType"></a>

### DisturbanceType


| Name | Number | Description |
| ---- | ------ | ----------- |
| DISTURBANCE_TYPE_NONE | 0 | continuous |
| DISTURBANCE_TYPE_PULSE | 1 | instantaneous |



<a name="morai_sim_api-actor-EgoCruiseType"></a>

### EgoCruiseType


| Name | Number | Description |
| ---- | ------ | ----------- |
| EGO_CRUISE_TYPE_UNSPECIFIED | 0 |  |
| EGO_CRUISE_TYPE_LINK | 1 |  |
| EGO_CRUISE_TYPE_CONSTANT | 2 |  |
| EGO_CRUISE_TYPE_END | 3 |  |



<a name="morai_sim_api-actor-GearMode"></a>

### GearMode


| Name | Number | Description |
| ---- | ------ | ----------- |
| GEAR_MODE_M | 0 |  |
| GEAR_MODE_P | 1 |  |
| GEAR_MODE_R | 2 |  |
| GEAR_MODE_N | 3 |  |
| GEAR_MODE_D | 4 |  |
| GEAR_MODE_L | 5 |  |



<a name="morai_sim_api-actor-LongCmdType"></a>

### LongCmdType


| Name | Number | Description |
| ---- | ------ | ----------- |
| LONG_CMD_TYPE_UNSPECIFIED | 0 |  |
| LONG_CMD_TYPE_THROTTLE | 1 |  |
| LONG_CMD_TYPE_SPEED | 2 |  |
| LONG_CMD_TYPE_ACCELERATION | 3 |  |
| LONG_CMD_TYPE_GHOST | 4 |  |



<a name="morai_sim_api-actor-NetworkCommType"></a>

### NetworkCommType


| Name | Number | Description |
| ---- | ------ | ----------- |
| NETWORK_COMM_TYPE_UNSPECIFIED | 0 |  |
| NETWORK_COMM_TYPE_UDP | 1 |  |
| NETWORK_COMM_TYPE_TCP | 2 |  |
| NETWORK_COMM_TYPE_ROS | 3 |  |
| NETWORK_COMM_TYPE_LCM | 4 |  |
| NETWORK_COMM_TYPE_SERIAL | 5 |  |
| NETWORK_COMM_TYPE_ROS_AUTO | 6 |  |
| NETWORK_COMM_TYPE_APOLLO | 7 |  |
| NETWORK_COMM_TYPE_END | 8 |  |



<a name="morai_sim_api-actor-NetworkConnetType"></a>

### NetworkConnetType


| Name | Number | Description |
| ---- | ------ | ----------- |
| NETWORK_CONNECT_TYPE_UNSPECIFIED | 0 |  |
| NETWORK_CONNECT_TYPE_EGO | 1 |  |
| NETWORK_CONNECT_TYPE_PUBSUB | 2 |  |
| NETWORK_CONNECT_TYPE_SIM | 3 |  |
| NETWORK_CONNECT_TYPE_END | 4 |  |



<a name="morai_sim_api-actor-NetworkItemType"></a>

### NetworkItemType


| Name | Number | Description |
| ---- | ------ | ----------- |
| NETWORK_ITEM_TYPE_UNSPECIFIED | 0 |  |
| NETWORK_ITEM_TYPE_HOST_IP | 1 |  |
| NETWORK_ITEM_TYPE_DESTINATION_IP | 2 |  |
| NETWORK_ITEM_TYPE_BRIDGE_IP | 3 |  |
| NETWORK_ITEM_TYPE_HOST_PORT | 4 |  |
| NETWORK_ITEM_TYPE_DESTINATION_PORT | 5 |  |
| NETWORK_ITEM_TYPE_BRIDGE_PORT | 6 |  |
| NETWORK_ITEM_TYPE_MESSAGE_TYPE | 7 |  |
| NETWORK_ITEM_TYPE_MESSAGE_TOPIC | 8 |  |
| NETWORK_ITEM_TYPE_MESSAGE_CHANNEL | 9 |  |
| NETWORK_ITEM_TYPE_SERIAL_FIELD | 10 |  |
| NETWORK_ITEM_TYPE_SERIAL_PORTNUMBER | 11 |  |
| NETWORK_ITEM_TYPE_SERIAL_BAUDRATE | 12 |  |
| NETWORK_ITEM_TYPE_SERIAL_PARITY | 13 |  |
| NETWORK_ITEM_TYPE_SERIAL_DATABITS | 14 |  |
| NETWORK_ITEM_TYPE_SERIAL_STOPBITS | 15 |  |
| NETWORK_ITEM_TYPE_SERIAL_FLOWCONTROL | 16 |  |
| NETWORK_ITEM_TYPE_SERVCIE_NAME | 17 |  |
| NETWORK_ITEM_TYPE_SRV | 18 |  |
| NETWORK_ITEM_TYPE_FRAME_ID | 19 |  |
| NETWORK_ITEM_TYPE_CHILDFRAME_ID | 20 |  |
| NETWORK_ITEM_TYPE_END | 21 |  |



<a name="morai_sim_api-actor-ObjectControlModeType"></a>

### ObjectControlModeType


| Name | Number | Description |
| ---- | ------ | ----------- |
| OBJECT_CONTROL_MODE_NORMAL | 0 |  |
| OBJECT_CONTROL_MODE_WAYPOINT | 1 |  |
| OBJECT_CONTROL_MODE_KINEMATICS | 2 |  |



<a name="morai_sim_api-actor-PUBSUB_TYPE"></a>

### PUBSUB_TYPE


| Name | Number | Description |
| ---- | ------ | ----------- |
| PUBSUB_TYPE_UNSPECIFIED | 0 |  |
| PUBSUB_TYPE_Common | 256 |  |
| PUBSUB_TYPE_ObjectInfoPublisher | 257 |  |
| PUBSUB_TYPE_TLStatusPublisher | 258 |  |
| PUBSUB_TYPE_TLCtrlSubscriber | 259 |  |
| PUBSUB_TYPE_MultiEgoTransformHandler | 260 |  |
| PUBSUB_TYPE_CollisionData | 261 |  |
| PUBSUB_TYPE_SensorPosSubscriber | 262 |  |
| PUBSUB_TYPE_GlobalIntersectionPublisher | 263 |  |
| PUBSUB_TYPE_IntersectionControlSubscriber | 264 |  |
| PUBSUB_TYPE_IntersectionStatusPublisher | 265 |  |
| PUBSUB_TYPE_SensorSyncDataSubscriber | 266 |  |
| PUBSUB_TYPE_TF2Publisher | 267 |  |
| PUBSUB_TYPE_VehicleCollisionInfoPublisher | 268 |  |
| PUBSUB_TYPE_SyncModeCmdServiceProvider | 269 |  |
| PUBSUB_TYPE_SyncModeWaitForTickServiceProvider | 270 |  |
| PUBSUB_TYPE_SyncModeInfoPublisher | 271 |  |
| PUBSUB_TYPE_SyncModeAddObjectSubscriber | 272 |  |
| PUBSUB_TYPE_SyncModeRemoveObjectSubscriber | 273 |  |
| PUBSUB_TYPE_SyncModeSetGearServiceProvider | 274 |  |
| PUBSUB_TYPE_SyncModeCtrlCmdServiceProvider | 275 |  |
| PUBSUB_TYPE_SyncModeSaveSensorDataServiceProvider | 276 |  |
| PUBSUB_TYPE_SyncModeMoraiSLServiceProvider | 277 |  |
| PUBSUB_TYPE_MandoObjectInfoPublisher | 278 |  |
| PUBSUB_TYPE_HILSMoraiInfoPublisher | 279 |  |
| PUBSUB_TYPE_FaultStatusPublisher | 280 |  |
| PUBSUB_TYPE_FaultStatusVehicleSubscriber | 281 |  |
| PUBSUB_TYPE_AutoeverIFSSubscriber | 282 |  |
| PUBSUB_TYPE_FaultStatusWheelSubscriber | 283 |  |
| PUBSUB_TYPE_FaultStatusSensorSubscriber | 284 |  |
| PUBSUB_TYPE_AutoeverInfoSubscriber | 285 |  |
| PUBSUB_TYPE_CustomMessage | 286 |  |
| PUBSUB_TYPE_SyncModeAddObjectServiceProvider | 287 |  |
| PUBSUB_TYPE_SyncModeRemoveObjectServiceProvider | 288 |  |
| PUBSUB_TYPE_XyCarCmdController | 289 |  |
| PUBSUB_TYPE_NpcGhostSubscriberExtended | 290 |  |
| PUBSUB_TYPE_TLStatusPublisher_SIM | 291 |  |
| PUBSUB_TYPE_TLCtrlSubscriber_SIM | 292 |  |
| PUBSUB_TYPE_IntersectionControlSubscriber_SIM | 293 |  |
| PUBSUB_TYPE_IntersectionStatusPublisher_SIM | 294 |  |
| PUBSUB_TYPE_ERP | 512 |  |
| PUBSUB_TYPE_ERPInfoPublisher | 513 |  |
| PUBSUB_TYPE_ERPSerialInfoPublisher | 514 |  |
| PUBSUB_TYPE_ERPCmdController | 515 |  |
| PUBSUB_TYPE_ERPObjectInfoPublisher | 516 |  |
| PUBSUB_TYPE_MORAI | 768 |  |
| PUBSUB_TYPE_MoraiAutowareInfoPublisher | 769 |  |
| PUBSUB_TYPE_MoraiInfoPublisher | 770 |  |
| PUBSUB_TYPE_MoraiCmdController | 771 |  |
| PUBSUB_TYPE_MoraiObjectInfoPublisher | 772 |  |
| PUBSUB_TYPE_MoraiSimProcHandleSubscriber | 773 |  |
| PUBSUB_TYPE_MoraiSimProcStatusPublisher | 774 |  |
| PUBSUB_TYPE_MoraiSLServiceProvider | 775 |  |
| PUBSUB_TYPE_MoraiLampsSubscriber | 776 |  |
| PUBSUB_TYPE_MoraiSimProcServiceProvider | 777 |  |
| PUBSUB_TYPE_MoraiTLServiceProvider | 778 |  |
| PUBSUB_TYPE_MoraiReplayInfoPublisher | 779 |  |
| PUBSUB_TYPE_MoraiEventCmdServiceProvider | 780 |  |
| PUBSUB_TYPE_MoraiVehicleSpecServiceProvider | 781 |  |
| PUBSUB_TYPE_MoraiMapSpecServiceProvider | 782 |  |
| PUBSUB_TYPE_MoraiSLSubscriber | 783 |  |
| PUBSUB_TYPE_AUTOWARE | 1024 |  |
| PUBSUB_TYPE_MoraiAutowareCmdController | 1025 |  |
| PUBSUB_TYPE_MoraiAutowareGear | 1026 |  |
| PUBSUB_TYPE_NAVER | 1280 |  |
| PUBSUB_TYPE_NaverSLSubscriber | 1281 |  |
| PUBSUB_TYPE_NaverSimProcHandleSubscriber | 1282 |  |
| PUBSUB_TYPE_NaverInfoPublisher_ObdAcceleratorPedal | 1283 |  |
| PUBSUB_TYPE_NaverInfoPublisher_ObdGear | 1284 |  |
| PUBSUB_TYPE_NaverInfoPublisher_ObdLamps | 1285 |  |
| PUBSUB_TYPE_NaverInfoPublisher_ObdSteeringAngle | 1286 |  |
| PUBSUB_TYPE_NaverInfoPublisher_ObdWheelSpeeds | 1287 |  |
| PUBSUB_TYPE_NaverInfoPublisher_ObdYawRate | 1288 |  |
| PUBSUB_TYPE_NaverInfoPublisher_VehiclePose | 1289 |  |
| PUBSUB_TYPE_NaverObjectInfoPublisher | 1290 |  |
| PUBSUB_TYPE_NaverSimProcStatusPublisher | 1291 |  |
| PUBSUB_TYPE_NaverTrafficLightPublisher | 1292 |  |
| PUBSUB_TYPE_NaverCmdController | 1293 |  |
| PUBSUB_TYPE_NaverSubscriber_ObdLamps | 1294 |  |
| PUBSUB_TYPE_NaverSLServiceProvider | 1295 |  |
| PUBSUB_TYPE_NaverSimProcServiceProvider | 1296 |  |
| PUBSUB_TYPE_NaverTLServiceProvider | 1297 |  |
| PUBSUB_TYPE_CBNU | 1536 |  |
| PUBSUB_TYPE_CBNUSLSubscriber | 1537 |  |
| PUBSUB_TYPE_CBNUCmdController | 1538 |  |
| PUBSUB_TYPE_CBNUInfoPublisher | 1539 |  |
| PUBSUB_TYPE_CBNUObjectInfoPublisher | 1540 |  |
| PUBSUB_TYPE_KAIST | 1792 |  |
| PUBSUB_TYPE_KaistSLSubscriber | 1793 |  |
| PUBSUB_TYPE_KaistCmdController | 1794 |  |
| PUBSUB_TYPE_KaistInfoPublisher | 1795 |  |
| PUBSUB_TYPE_KaistObjectInfoPublisher | 1796 |  |
| PUBSUB_TYPE_WECAR | 2048 |  |
| PUBSUB_TYPE_WeCarCmdController | 2049 |  |
| PUBSUB_TYPE_WeCarInfoPublisher | 2050 |  |
| PUBSUB_TYPE_WeCarInfoVescStatePublisher | 2051 |  |
| PUBSUB_TYPE_WeCarInfoSteerPublisher | 2052 |  |
| PUBSUB_TYPE_SSAFY | 2304 |  |
| PUBSUB_TYPE_SSAFYCmdController | 2305 |  |
| PUBSUB_TYPE_SSAFYTurtleBotInfoPublisher | 2306 |  |
| PUBSUB_TYPE_SSAFYObjectStatusPublisher | 2307 |  |
| PUBSUB_TYPE_SSAFYObjectControlSubscriber | 2308 |  |
| PUBSUB_TYPE_SSAFYEnviromentInfoPublisher | 2309 |  |
| PUBSUB_TYPE_SSAFYStuffObjectControlSubscriber | 2310 |  |
| PUBSUB_TYPE_SSAFYStuffObjectInfoPublisher | 2311 |  |
| PUBSUB_TYPE_KAISTGHOST | 2560 |  |
| PUBSUB_TYPE_KaistGhostCmdController | 2561 |  |
| PUBSUB_TYPE_MORAIGHOST | 2816 |  |
| PUBSUB_TYPE_MoraiGhostCmdController | 2817 |  |
| PUBSUB_TYPE_MoraiNpcGhostController | 2818 |  |
| PUBSUB_TYPE_SCOUTMINI | 3072 |  |
| PUBSUB_TYPE_ScoutCmdController | 3073 |  |
| PUBSUB_TYPE_ScoutInfoPublisher | 3074 |  |
| PUBSUB_TYPE_ScoutLightCmdSubscriber | 3075 |  |
| PUBSUB_TYPE_CYBER | 3328 |  |
| PUBSUB_TYPE_CyberCmdController | 3329 |  |
| PUBSUB_TYPE_CyberChassisPublisher | 3330 |  |
| PUBSUB_TYPE_CyberBestPosePublisher | 3331 |  |
| PUBSUB_TYPE_CyberInsStatPublisher | 3332 |  |
| PUBSUB_TYPE_CyberOdometryPublisher | 3333 |  |
| PUBSUB_TYPE_CyberCorrectedImuPublisher | 3334 |  |
| PUBSUB_TYPE_CyberImuPublisher | 3335 |  |
| PUBSUB_TYPE_ERPV2 | 3584 |  |
| PUBSUB_TYPE_ERPv2CmdController | 3585 |  |
| PUBSUB_TYPE_ERPv2InfoPublisher | 3586 |  |
| PUBSUB_TYPE_ERPv2ObjectInfoPublisher | 3587 |  |
| PUBSUB_TYPE_ERPv2SerialInfoPublisher | 3588 |  |
| PUBSUB_TYPE_WEBOT | 3840 |  |
| PUBSUB_TYPE_WeBOTCmdController | 3841 |  |
| PUBSUB_TYPE_WeBOTInfoSteerPublisher | 3842 |  |
| PUBSUB_TYPE_WeBOTInfoVescStatePublisher | 3843 |  |
| PUBSUB_TYPE_PR | 4096 |  |
| PUBSUB_TYPE_PRCmdController | 4097 |  |
| PUBSUB_TYPE_PRStatusPublisher | 4098 |  |
| PUBSUB_TYPE_PREventServiceProvider | 4099 |  |
| PUBSUB_TYPE_DIFFERETIAL_DRIVE | 4352 |  |
| PUBSUB_TYPE_MoraiDdCmdController | 4353 |  |
| PUBSUB_TYPE_MoraiDdInfoPublisher | 4354 |  |
| PUBSUB_TYPE_AUTOEVERGHOST | 4608 |  |
| PUBSUB_TYPE_GhostCmdControllerExtended | 4809 |  |
| PUBSUB_TYPE_GRPC | 4864 |  |
| PUBSUB_TYPE_MoraiService | 4865 |  |
| PUBSUB_TYPE_AnsysAVxIntegrationService | 4866 |  |
| PUBSUB_TYPE_END | 4867 |  |



<a name="morai_sim_api-actor-PathOffsetType"></a>

### PathOffsetType


| Name | Number | Description |
| ---- | ------ | ----------- |
| PATH_OFFSET_TYPE_UNSPECIFIED | 0 |  |
| PATH_OFFSET_TYPE_FIX | 1 | 설정 값으로 고정 |
| PATH_OFFSET_TYPE_RANDOM_GAUSSIAN | 2 | Gaussian distribution (zero mean, unit variance) |
| PATH_OFFSET_TYPE_END | 3 |  |



<a name="morai_sim_api-actor-VehicleClass"></a>

### VehicleClass


| Name | Number | Description |
| ---- | ------ | ----------- |
| VEHICLE_CLASS_UNSPECIFIED | 0 |  |
| VEHICLE_CLASS_SEDAN | 1 |  |
| VEHICLE_CLASS_SUV | 2 |  |
| VEHICLE_CLASS_BUS | 3 |  |
| VEHICLE_CLASS_TRUCK | 4 |  |
| VEHICLE_CLASS_WAGON | 5 |  |
| VEHICLE_CLASS_MISC | 6 |  |
| VEHICLE_CLASS_MPV | 7 |  |
| VEHICLE_CLASS_CUSTOM | 8 |  |
| VEHICLE_CLASS_RANDOM | 9 |  |
| VEHICLE_CLASS_END | 10 |  |



<a name="morai_sim_api-actor-VehicleControlMode"></a>

### VehicleControlMode


| Name | Number | Description |
| ---- | ------ | ----------- |
| VEHICLE_CONTROL_UNSPECIFIED | 0 |  |
| VEHICLE_CONTROL_KEYBOARD | 1 |  |
| VEHICLE_CONTROL_GAME_WHEEL | 2 |  |
| VEHICLE_CONTROL_AUTO_MODE | 3 |  |
| VEHICLE_CONTROL_AUTO_MODE_LATERAL | 4 |  |
| VEHICLE_CONTROL_AUTO_MODE_LONGITUDINAL | 5 |  |
| VEHICLE_CONTROL_CRUISE_MODE | 6 |  |
| VEHICLE_CONTROL_SYNCHRONOUS_MODE | 7 |  |



<a name="morai_sim_api-actor-VehicleFaultClass"></a>

### VehicleFaultClass


| Name | Number | Description |
| ---- | ------ | ----------- |
| VEHICLE_FAULT_CLASS_UNSPECIFIED | 0 |  |
| VEHICLE_FAULT_CLASS_TIMING | 1 |  |
| VEHICLE_FAULT_CLASS_DATA | 2 |  |
| VEHICLE_FAULT_CLASS_HARDWARE | 3 |  |



<a name="morai_sim_api-actor-VehicleFaultLocation"></a>

### VehicleFaultLocation


| Name | Number | Description |
| ---- | ------ | ----------- |
| VEHICLE_FAULT_LOCATION_UNSPECIFIED | 0 |  |
| VEHICLE_FAULT_LOCATION_ACCEL | 2 |  |
| VEHICLE_FAULT_LOCATION_BRAKE | 3 |  |
| VEHICLE_FAULT_LOCATION_STEERING | 4 |  |



<a name="morai_sim_api-actor-VehicleFaultSubclass"></a>

### VehicleFaultSubclass


| Name | Number | Description |
| ---- | ------ | ----------- |
| VEHICLE_FAULT_SUBCLASS_UNSPECIFIED | 0 | 최상위 digit은 fault class와 일치하여야 한다 |
| VEHICLE_FAULT_SUBCLASS_LOSS_AND_TIMEOUT | 101 |  |
| VEHICLE_FAULT_SUBCLASS_DELAYED | 102 |  |
| VEHICLE_FAULT_SUBCLASS_OPEN | 201 |  |
| VEHICLE_FAULT_SUBCLASS_SHORT | 202 |  |
| VEHICLE_FAULT_SUBCLASS_OFFSET | 203 |  |
| VEHICLE_FAULT_SUBCLASS_STUCK_IN_RANGE | 204 |  |
| VEHICLE_FAULT_SUBCLASS_OUT_OF_DATA | 205 |  |
| VEHICLE_FAULT_SUBCLASS_DRIFT_AND_OSCILLATION | 206 |  |
| VEHICLE_FAULT_SUBCLASS_PUNCTURE | 301 |  |
| VEHICLE_FAULT_SUBCLASS_TRANSFORM | 302 |  |



<a name="morai_sim_api-actor-VehicleFaultType"></a>

### VehicleFaultType


| Name | Number | Description |
| ---- | ------ | ----------- |
| VEHICLE_FAULT_TYPE_CONTROL | 0 |  |
| VEHICLE_FAULT_TYPE_TIRE | 1 |  |
| VEHICLE_FAULT_TYPE_SENSOR | 2 |  |



<a name="morai_sim_api-actor-VehicleLimiterType"></a>

### VehicleLimiterType


| Name | Number | Description |
| ---- | ------ | ----------- |
| VEHICLE_LIMITER_TYPE_ACCEL | 0 |  |
| VEHICLE_LIMITER_TYPE_BREAK | 1 |  |
| VEHICLE_LIMITER_TYPE_STEER | 2 |  |



<a name="morai_sim_api-actor-VehicleTurnSignal"></a>

### VehicleTurnSignal


| Name | Number | Description |
| ---- | ------ | ----------- |
| VEHICLE_TURN_SIGNAL_UNSPECIFIED | 0 |  |
| VEHICLE_TURN_SIGNAL_LEFT | 1 |  |
| VEHICLE_TURN_SIGNAL_RIGHT | 2 |  |
| VEHICLE_TURN_SIGNAL_ALL | 3 |  |


 

 

 



<a name="morai_actor_actor_get-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/actor/actor_get.proto



<a name="morai_sim_api-actor-ActorState"></a>

### ActorState
Actor 상태


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| bounding_box | [morai_sim_api.BoundingBox](#morai_sim_api-BoundingBox) |  |  |
| transform | [morai_sim_api.Transform](#morai_sim_api-Transform) |  |  |
| velocity | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | local |
| angular_velocity | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  |  |
| acceleration | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  |  |
| vehicle_state | [VehicleState](#morai_sim_api-actor-VehicleState) |  | Actor가 차량인 경우에만 존재 |
| global_velocity | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  |  |






<a name="morai_sim_api-actor-ActorStates"></a>

### ActorStates
Actor 상태


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| states | [ActorState](#morai_sim_api-actor-ActorState) | repeated |  |
| sync_mode_tick_count | [uint64](#uint64) |  |  |
| timestamp | [int64](#int64) |  |  |






<a name="morai_sim_api-actor-CurVehicleControlMode"></a>

### CurVehicleControlMode
차량의 현재 제어 모드


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [VehicleControlMode](#morai_sim_api-actor-VehicleControlMode) |  |  |






<a name="morai_sim_api-actor-DynamicsLevel"></a>

### DynamicsLevel
MORAI SIM에 설정된 차량의 정보


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| level | [int32](#int32) |  | dynamics 구현 정도 |
| ego | [string](#string) |  | 적합성 |
| npc | [string](#string) |  | 적합성 |






<a name="morai_sim_api-actor-GetAllActorsFilter"></a>

### GetAllActorsFilter
모든 Actor들의 상태를 요청하기 위한 필터


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| client_key | [string](#string) |  | 요청할 클라이언트의 키. 키가 설정되지 않으면 MORAI SIM에서 관리하는 아이디로 상태값을 전달한다. |
| vehicle | [bool](#bool) |  | 차량 타입 actor의 상태 수신 여부 |
| pedestrian | [bool](#bool) |  | 보행자 타입 actor의 상태 수신 여부 |
| obstacle | [bool](#bool) |  | 장애물 타입 actor의 상태 수신 여부 |






<a name="morai_sim_api-actor-VehicleSpec"></a>

### VehicleSpec
차량 제원


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sub_category | [VehicleClass](#morai_sim_api-actor-VehicleClass) |  |  |
| length | [float](#float) |  | [Unit : m] |
| width | [float](#float) |  | [Unit : m] |
| height | [float](#float) |  | [Unit : m] |
| wheel_base | [float](#float) |  | [Unit : m] |
| front_overhang | [float](#float) |  | [Unit : m] |
| rear_overhang | [float](#float) |  | [Unit : m] |
| dynamics_level | [DynamicsLevel](#morai_sim_api-actor-DynamicsLevel) | repeated |  |
| max_steering_angle | [float](#float) |  | [Unit : Deg] |
| wheel_radius | [float](#float) |  | [Unit : m] |






<a name="morai_sim_api-actor-VehicleState"></a>

### VehicleState
차량 상태


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| throttle | [float](#float) |  |  |
| steer | [float](#float) |  | -1~1 |
| brake | [float](#float) |  |  |
| front_wheel_angle | [float](#float) |  |  |
| gear_mode | [GearMode](#morai_sim_api-actor-GearMode) |  |  |
| current_link_info | [morai_sim_api.map.LinkInfo](#morai_sim_api-map-LinkInfo) |  |  |
| remaining_distance | [float](#float) |  |  |
| remaining_link_count | [int32](#int32) |  |  |
| is_pass_des_pos | [bool](#bool) |  |  |
| tl_id | [morai_sim_api.ObjectIdentifier](#morai_sim_api-ObjectIdentifier) |  |  |
| tl_color | [morai_sim_api.infrastructure.TrafficLightColor](#morai_sim_api-infrastructure-TrafficLightColor) |  |  |
| collision_objects | [string](#string) | repeated |  |





 

 

 

 



<a name="morai_actor_actor_network-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/actor/actor_network.proto



<a name="morai_sim_api-actor-NetworkIpSetting"></a>

### NetworkIpSetting
아이피 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| connect_type | [NetworkConnetType](#morai_sim_api-actor-NetworkConnetType) |  |  |
| items | [NetworkItem](#morai_sim_api-actor-NetworkItem) | repeated |  |






<a name="morai_sim_api-actor-NetworkItem"></a>

### NetworkItem
네트워크 아이템


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [NetworkItemType](#morai_sim_api-actor-NetworkItemType) |  |  |
| value | [string](#string) |  |  |






<a name="morai_sim_api-actor-NetworkProtocolItem"></a>

### NetworkProtocolItem
프로토콜 아이템


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| protocol | [PUBSUB_TYPE](#morai_sim_api-actor-PUBSUB_TYPE) |  |  |
| items | [NetworkItem](#morai_sim_api-actor-NetworkItem) | repeated |  |






<a name="morai_sim_api-actor-NetworkProtocolSetting"></a>

### NetworkProtocolSetting
프로토콤 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| comm_type | [NetworkCommType](#morai_sim_api-actor-NetworkCommType) |  |  |
| items | [NetworkProtocolItem](#morai_sim_api-actor-NetworkProtocolItem) | repeated |  |





 

 

 

 



<a name="morai_actor_actor_set-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/actor/actor_set.proto



<a name="morai_sim_api-actor-ActorScale"></a>

### ActorScale



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| scale | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  |  |






<a name="morai_sim_api-actor-AnimationParam"></a>

### AnimationParam
Animation 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| enabled | [bool](#bool) |  |  |
| object_type | [AnimationObjectType](#morai_sim_api-actor-AnimationObjectType) |  |  |
| animation_key | [string](#string) |  |  |






<a name="morai_sim_api-actor-EgoCruiseControl"></a>

### EgoCruiseControl



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| cruise_on | [bool](#bool) |  |  |
| cruise_type | [EgoCruiseType](#morai_sim_api-actor-EgoCruiseType) |  |  |
| link_speed_ratio | [int32](#int32) |  |  |
| constant_velocity | [float](#float) |  |  |






<a name="morai_sim_api-actor-EgoSetting"></a>

### EgoSetting



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ego_id | [string](#string) |  | Client에서 호출할 Ego 차량의 아이디 |
| label | [string](#string) |  | 화면에 표출할 Ego 차량의 label |
| client_key | [string](#string) |  |  |






<a name="morai_sim_api-actor-EnableActor"></a>

### EnableActor
Actor Enable


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| enable | [bool](#bool) |  |  |






<a name="morai_sim_api-actor-FaultInjectionCtrl"></a>

### FaultInjectionCtrl



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fault_location | [VehicleFaultLocation](#morai_sim_api-actor-VehicleFaultLocation) |  | 차량의 fault 발생 장치 |
| fault_class | [VehicleFaultClass](#morai_sim_api-actor-VehicleFaultClass) |  | fault 대분류 |
| fault_subclass | [VehicleFaultSubclass](#morai_sim_api-actor-VehicleFaultSubclass) |  | fault 소분류 |






<a name="morai_sim_api-actor-FaultInjectionSensor"></a>

### FaultInjectionSensor



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sensor_id | [string](#string) |  |  |
| fault_class | [VehicleFaultClass](#morai_sim_api-actor-VehicleFaultClass) |  |  |
| fault_subclass | [VehicleFaultSubclass](#morai_sim_api-actor-VehicleFaultSubclass) |  |  |
| local_position_offset | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  |  |
| local_rotation_offset | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  |  |






<a name="morai_sim_api-actor-FaultInjectionTire"></a>

### FaultInjectionTire



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tire_index | [int32](#int32) |  |  |
| fault_class | [VehicleFaultClass](#morai_sim_api-actor-VehicleFaultClass) |  |  |
| fault_subclass | [VehicleFaultSubclass](#morai_sim_api-actor-VehicleFaultSubclass) |  |  |






<a name="morai_sim_api-actor-NetworkConfig"></a>

### NetworkConfig



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| enabled | [bool](#bool) |  |  |
| comm_type | [NetworkCommType](#morai_sim_api-actor-NetworkCommType) |  |  |
| frame_rate | [int32](#int32) |  |  |
| protocol_settings | [NetworkProtocolSetting](#morai_sim_api-actor-NetworkProtocolSetting) |  |  |
| ip_settings | [NetworkIpSetting](#morai_sim_api-actor-NetworkIpSetting) | repeated |  |






<a name="morai_sim_api-actor-PedestrianWaypointInfo"></a>

### PedestrianWaypointInfo
보행자 이동 경로 매개변수


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| is_create | [bool](#bool) |  |  |
| waypoints | [PedestrianWaypoints](#morai_sim_api-actor-PedestrianWaypoints) |  |  |






<a name="morai_sim_api-actor-SetTransformParam"></a>

### SetTransformParam
Actor의 Transform 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| transform | [morai_sim_api.Transform](#morai_sim_api-Transform) |  |  |






<a name="morai_sim_api-actor-SetVelocityParam"></a>

### SetVelocityParam
Actor의 속도 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| velocity | [float](#float) |  |  |






<a name="morai_sim_api-actor-TrainSignalLightInfo"></a>

### TrainSignalLightInfo



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| color | [morai_sim_api.infrastructure.TrafficLightColor](#morai_sim_api-infrastructure-TrafficLightColor) |  |  |






<a name="morai_sim_api-actor-VehicleControlModeParam"></a>

### VehicleControlModeParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| mode | [VehicleControlMode](#morai_sim_api-actor-VehicleControlMode) |  |  |






<a name="morai_sim_api-actor-VehicleDestination"></a>

### VehicleDestination



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| decision_range | [float](#float) |  |  |
| position | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  |  |






<a name="morai_sim_api-actor-VehicleDisturbance"></a>

### VehicleDisturbance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| situation | [DisturbanceLocation](#morai_sim_api-actor-DisturbanceLocation) |  | 장애 발생 위치 |
| behavior | [DisturbanceType](#morai_sim_api-actor-DisturbanceType) |  | 장애 유형 |
| duration | [float](#float) |  | 지속 시간 (초) |
| magnitude | [float](#float) |  | 장애 정도 |






<a name="morai_sim_api-actor-VehicleDynamicsMass"></a>

### VehicleDynamicsMass
차량의 질량 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| mass | [float](#float) |  | kg |
| reset | [bool](#bool) |  |  |






<a name="morai_sim_api-actor-VehicleDynamicsSpeedLimit"></a>

### VehicleDynamicsSpeedLimit
차량의 최고 속도 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| speed_limiter | [bool](#bool) |  | 속력 제한 flag. True : 적용, False 해제. |
| speed_limit | [float](#float) |  | 제한 하려는 속력 (m/s) |
| reset | [bool](#bool) |  |  |






<a name="morai_sim_api-actor-VehicleDynamicsSteer"></a>

### VehicleDynamicsSteer
차량 앞바퀴의 최대 조향각 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| max_steer_angle | [float](#float) |  |  |
| reset | [bool](#bool) |  |  |






<a name="morai_sim_api-actor-VehicleFaultInjection"></a>

### VehicleFaultInjection



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| type | [VehicleFaultType](#morai_sim_api-actor-VehicleFaultType) |  |  |
| control | [FaultInjectionCtrl](#morai_sim_api-actor-FaultInjectionCtrl) | repeated |  |
| tire | [FaultInjectionTire](#morai_sim_api-actor-FaultInjectionTire) | repeated |  |
| sensor | [FaultInjectionSensor](#morai_sim_api-actor-FaultInjectionSensor) | repeated |  |






<a name="morai_sim_api-actor-VehicleGear"></a>

### VehicleGear



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| gear | [GearMode](#morai_sim_api-actor-GearMode) |  |  |






<a name="morai_sim_api-actor-VehicleLimiter"></a>

### VehicleLimiter
차량의 리미터 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| limiter_type | [VehicleLimiterType](#morai_sim_api-actor-VehicleLimiterType) |  | limiter type |
| min_saturation | [float](#float) |  | Acc, Break: 최소값 0 steer: 최소값 -1 |
| max_saturation | [float](#float) |  | Acc, Break: 최대값 1 steer: 최대값 1 |
| falling_rate | [float](#float) |  | Acc, Break: negative value steer: -rad/s |
| rising_rate | [float](#float) |  | Acc, Break: positive value steer: rad/s |
| reset | [bool](#bool) |  |  |






<a name="morai_sim_api-actor-VehiclePathOffset"></a>

### VehiclePathOffset



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| value | [float](#float) |  |  |
| lat_bias_mode | [PathOffsetType](#morai_sim_api-actor-PathOffsetType) |  |  |






<a name="morai_sim_api-actor-VehicleRoute"></a>

### VehicleRoute



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| decision_range | [float](#float) |  |  |
| links | [morai_sim_api.map.LinkInfo](#morai_sim_api-map-LinkInfo) | repeated |  |






<a name="morai_sim_api-actor-VehicleSteer"></a>

### VehicleSteer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| steer | [float](#float) |  |  |






<a name="morai_sim_api-actor-VehicleTailLight"></a>

### VehicleTailLight



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| signal | [VehicleTurnSignal](#morai_sim_api-actor-VehicleTurnSignal) |  |  |





 

 

 

 



<a name="morai_actor_actor_spawn-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/actor/actor_spawn.proto



<a name="morai_sim_api-actor-ActorSpawnInfo"></a>

### ActorSpawnInfo
Actor spawn을 위한 공통 변수


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actor_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  | Actor 정보 |
| transform | [morai_sim_api.Transform](#morai_sim_api-Transform) |  | Actor의 위치와 자세 |
| model_name | [string](#string) |  | Actor의 모델 명 |
| label | [string](#string) |  | MORAI SIM에서 보여줄 Actor의 Label |
| is_multi_object_one_mode | [bool](#bool) |  | true : merged false : seperate |
| color | [morai_sim_api.UintColor](#morai_sim_api-UintColor) |  | vehicle color |
| label_color | [morai_sim_api.UintColor](#morai_sim_api-UintColor) |  | label color |






<a name="morai_sim_api-actor-ObstacleSpawnParam"></a>

### ObstacleSpawnParam
장애물 스폰 매개변수


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| spawn_info | [ActorSpawnInfo](#morai_sim_api-actor-ActorSpawnInfo) |  |  |
| scale | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  |  |






<a name="morai_sim_api-actor-PedestrianSpawnParam"></a>

### PedestrianSpawnParam
보행자 스폰 매개변수


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| spawn_info | [ActorSpawnInfo](#morai_sim_api-actor-ActorSpawnInfo) |  |  |
| velocity | [float](#float) |  |  |
| active_dist | [float](#float) |  |  |
| move_dist | [float](#float) |  |  |
| start_action | [bool](#bool) |  |  |
| waypoints | [PedestrianWaypoints](#morai_sim_api-actor-PedestrianWaypoints) |  |  |






<a name="morai_sim_api-actor-PedestrianWaypoint"></a>

### PedestrianWaypoint



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| waypoint | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | waypoint 좌표 |
| pause_time | [float](#float) |  | waypoint 도달 시 정지해있는 시간 unit : sec |
| speed | [float](#float) |  | 보행 속도 kph |






<a name="morai_sim_api-actor-PedestrianWaypoints"></a>

### PedestrianWaypoints



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| waypoints | [PedestrianWaypoint](#morai_sim_api-actor-PedestrianWaypoint) | repeated |  |






<a name="morai_sim_api-actor-VehicleSpawnParam"></a>

### VehicleSpawnParam
차량 스폰 매개변수


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| spawn_info | [ActorSpawnInfo](#morai_sim_api-actor-ActorSpawnInfo) |  |  |
| velocity | [double](#double) |  |  |
| pause | [bool](#bool) |  |  |
| multi_ego | [bool](#bool) |  |  |





 

 

 

 



<a name="morai_environment_env_visibility-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/environment/env_visibility.proto



<a name="morai_sim_api-environment-EnvVisibility"></a>

### EnvVisibility



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [EnvVisibilityType](#morai_sim_api-environment-EnvVisibilityType) |  |  |
| is_visible | [bool](#bool) |  |  |





 

 

 

 



<a name="morai_environment_environment-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/environment/environment.proto


 

 

 


<a name="morai_sim_api-environment-Environment"></a>

### Environment
시뮬레이션 환경 관련 서비스

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetTime | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [SimulationTime](#morai_sim_api-environment-SimulationTime) | 시뮬레이션 시간 조회 |
| SetTime | [SimulationTime](#morai_sim_api-environment-SimulationTime) | [.morai_sim_api.Result](#morai_sim_api-Result) | 시뮬레이션 시간 설정 |
| GetWeather | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [Weather](#morai_sim_api-environment-Weather) | 날씨 조회 |
| SetWeather | [Weather](#morai_sim_api-environment-Weather) | [.morai_sim_api.Result](#morai_sim_api-Result) | 날씨 설정 |
| GetSeason | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [Season](#morai_sim_api-environment-Season) | 계절 조회 |
| SetSeason | [Season](#morai_sim_api-environment-Season) | [.morai_sim_api.Result](#morai_sim_api-Result) | 계절 변경 |
| GetRoadFriction | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.FloatValue](#morai_sim_api-FloatValue) | 도로면 마찰 조회 |
| SetRoadFriction | [.morai_sim_api.FloatValue](#morai_sim_api-FloatValue) | [.morai_sim_api.Result](#morai_sim_api-Result) | 도로면 마찰 변경 |
| SetVisibility | [EnvVisibility](#morai_sim_api-environment-EnvVisibility) | [.morai_sim_api.Result](#morai_sim_api-Result) | 맵 환경 요소 가시화 |

 



<a name="morai_environment_environment_enum-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/environment/environment_enum.proto


 


<a name="morai_sim_api-environment-EnvVisibilityType"></a>

### EnvVisibilityType


| Name | Number | Description |
| ---- | ------ | ----------- |
| ENV_VISIBILITY_TYPE_PUDDLE | 0 |  |



<a name="morai_sim_api-environment-SeasonType"></a>

### SeasonType


| Name | Number | Description |
| ---- | ------ | ----------- |
| SEASON_TYPE_WINTER | 0 |  |
| SEASON_TYPE_SPRING | 1 |  |
| SEASON_TYPE_SUMMER | 2 |  |
| SEASON_TYPE_FALL | 3 |  |



<a name="morai_sim_api-environment-WeatherType"></a>

### WeatherType


| Name | Number | Description |
| ---- | ------ | ----------- |
| WEATHER_TYPE_SUNNY | 0 |  |
| WEATHER_TYPE_CLOUDY | 1 |  |
| WEATHER_TYPE_FOGGY | 2 |  |
| WEATHER_TYPE_STORM | 3 |  |
| WEATHER_TYPE_RAINY | 4 |  |
| WEATHER_TYPE_SNOWY | 5 |  |


 

 

 



<a name="morai_environment_season-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/environment/season.proto



<a name="morai_sim_api-environment-Season"></a>

### Season



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [SeasonType](#morai_sim_api-environment-SeasonType) |  |  |





 

 

 

 



<a name="morai_environment_time-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/environment/time.proto



<a name="morai_sim_api-environment-SimulationTime"></a>

### SimulationTime
시뮬레이션 시간


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| hour | [int32](#int32) |  | 시간 (0~24h) |
| data_only | [bool](#bool) |  | 데이터만 변경할 것인지 여부 |
| instantly | [bool](#bool) |  | 신규 추가 |





 

 

 

 



<a name="morai_environment_weather-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/environment/weather.proto



<a name="morai_sim_api-environment-Weather"></a>

### Weather



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [WeatherType](#morai_sim_api-environment-WeatherType) |  |  |
| instantly | [bool](#bool) |  | 신규 추가 |





 

 

 

 



<a name="morai_infrastructure_infrastructure-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/infrastructure/infrastructure.proto


 

 

 


<a name="morai_sim_api-infrastructure-Infrastructure"></a>

### Infrastructure
신호등, RSU(Road Side Unit)등 시뮬레이션 인프라의 상태를 조회하고 제어하는 기능

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetTrafficLightInfo | [GetTrafficLightInfoParam](#morai_sim_api-infrastructure-GetTrafficLightInfoParam) | [TrafficLightInfo](#morai_sim_api-infrastructure-TrafficLightInfo) | 링크 또는 신호등의 아이디를 통해 신호등 상태 획득 |
| SetTrafficLightState | [TrafficLightStateParam](#morai_sim_api-infrastructure-TrafficLightStateParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | 신호등의 상태 변경 |
| GetIntersectionTLInfo | [.morai_sim_api.ObjectIdentifier](#morai_sim_api-ObjectIdentifier) | [IntersectionState](#morai_sim_api-infrastructure-IntersectionState) | 교차로 신호등 상태 획득 |
| SetIntersectionPhase | [IntersectionPhase](#morai_sim_api-infrastructure-IntersectionPhase) | [.morai_sim_api.Result](#morai_sim_api-Result) | 교차로 phase 변경 |
| SetIntersectionSchedule | [IntersectionSchedule](#morai_sim_api-infrastructure-IntersectionSchedule) | [.morai_sim_api.Result](#morai_sim_api-Result) | 교차로 schedule 변경 |

 



<a name="morai_infrastructure_infrastructure_enum-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/infrastructure/infrastructure_enum.proto


 


<a name="morai_sim_api-infrastructure-GetTrafficLightInfoType"></a>

### GetTrafficLightInfoType


| Name | Number | Description |
| ---- | ------ | ----------- |
| GET_TL_INFO_UNSPECIFIED | 0 |  |
| GET_TL_INFO_BY_LINK_ID | 1 |  |
| GET_TL_INFO_BY_TL_ID | 2 |  |



<a name="morai_sim_api-infrastructure-TrafficLightColor"></a>

### TrafficLightColor


| Name | Number | Description |
| ---- | ------ | ----------- |
| TL_COLOR_UNSPECIFIED | 0 |  |
| TL_COLOR_R | 1 | 0b000000000001 |
| TL_COLOR_Y | 4 | 0b000000000100 |
| TL_COLOR_SG | 16 | 0b000000010000 |
| TL_COLOR_LG | 32 | 0b000000100000 |
| TL_COLOR_RG | 64 | 0b000001000000 |
| TL_COLOR_UTG | 128 | 0b000010000000 |
| TL_COLOR_ULG | 256 | 0b000100000000 |
| TL_COLOR_URG | 512 | 0b001000000000 |
| TL_COLOR_LLG | 1024 | 0b010000000000 |
| TL_COLOR_LRG | 2048 | 0b100000000000 |
| TL_COLOR_R_WITH_Y | 5 | R | Y |
| TL_COLOR_Y_WITH_G | 20 | Y | SG |
| TL_COLOR_Y_WITH_GLEFT | 36 | Y | LG |
| TL_COLOR_G_WITH_GLEFT | 48 | SG | LG |
| TL_COLOR_R_WITH_GLEFT | 33 | R | LG |
| TL_COLOR_LLG_SG | 1040 | SG | LLG |
| TL_COLOR_R_LLG | 1025 | R | LLG |
| TL_COLOR_ULG_URG | 768 | ULG | URG |
| TL_COLOR_UNDEFINED | -1 |  |
| TL_COLOR_NOT_DETECTED | -2 |  |


 

 

 



<a name="morai_infrastructure_intersection-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/infrastructure/intersection.proto



<a name="morai_sim_api-infrastructure-IntersectionPhase"></a>

### IntersectionPhase
교차로 상태(Phase) 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [morai_sim_api.ObjectIdentifier](#morai_sim_api-ObjectIdentifier) |  | 교차로 아이디 |
| phase | [int32](#int32) |  | 변경할 교차로의 상태(Phase) |






<a name="morai_sim_api-infrastructure-IntersectionSchedule"></a>

### IntersectionSchedule
교차로 스케쥴


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [morai_sim_api.ObjectIdentifier](#morai_sim_api-ObjectIdentifier) |  | 교차로 아이디 |
| vehicle | [TrafficLightSchedule.Vehicle](#morai_sim_api-infrastructure-TrafficLightSchedule-Vehicle) | repeated | 차량 신호등 스케쥴 |
| yellow | [TrafficLightSchedule.Yellow](#morai_sim_api-infrastructure-TrafficLightSchedule-Yellow) | repeated | 노랑 신호등 스케즁 |
| pedestrian | [TrafficLightSchedule.Pedestrian](#morai_sim_api-infrastructure-TrafficLightSchedule-Pedestrian) | repeated | 보행자 신호등 스케쥴 |






<a name="morai_sim_api-infrastructure-IntersectionState"></a>

### IntersectionState
교차로 상태


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| traffic_lights | [TrafficLightInfo](#morai_sim_api-infrastructure-TrafficLightInfo) | repeated | 교차로의 신호등 정보 |
| phase | [int32](#int32) |  | 교차로 스케쥴 phase |





 

 

 

 



<a name="morai_infrastructure_traffic_light-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/infrastructure/traffic_light.proto



<a name="morai_sim_api-infrastructure-GetTrafficLightInfoParam"></a>

### GetTrafficLightInfoParam
신호등 정보 조회를 위한 매개변수


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [GetTrafficLightInfoType](#morai_sim_api-infrastructure-GetTrafficLightInfoType) |  | 요청 타입 |
| value | [string](#string) |  | 값 |






<a name="morai_sim_api-infrastructure-TrafficLightInfo"></a>

### TrafficLightInfo
신호등 정보


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [morai_sim_api.ObjectIdentifier](#morai_sim_api-ObjectIdentifier) |  | 신호등 아이디, 신호등 상태를 얻어오지 못하면 비어있는 문자열을 반환한다. |
| color | [TrafficLightColor](#morai_sim_api-infrastructure-TrafficLightColor) |  | 신호등의 상태 |






<a name="morai_sim_api-infrastructure-TrafficLightInfoList"></a>

### TrafficLightInfoList
신호등 정보 리스트


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| res_list | [TrafficLightInfo](#morai_sim_api-infrastructure-TrafficLightInfo) | repeated |  |






<a name="morai_sim_api-infrastructure-TrafficLightSchedule"></a>

### TrafficLightSchedule
신호등 스케쥴. 신호등 스케쥴은 교차로를 통해 설정한다.






<a name="morai_sim_api-infrastructure-TrafficLightSchedule-Pedestrian"></a>

### TrafficLightSchedule.Pedestrian



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tl_state_idx | [int32](#int32) |  |  |
| synced_tl_idx | [int32](#int32) |  |  |
| before_sec | [int32](#int32) |  |  |
| green_light_sec | [int32](#int32) |  |  |
| flicker_light_sec | [int32](#int32) |  |  |






<a name="morai_sim_api-infrastructure-TrafficLightSchedule-Vehicle"></a>

### TrafficLightSchedule.Vehicle



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| duration | [int32](#int32) |  |  |
| str_light_color_list | [string](#string) | repeated |  |






<a name="morai_sim_api-infrastructure-TrafficLightSchedule-Yellow"></a>

### TrafficLightSchedule.Yellow



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| duration | [int32](#int32) |  |  |






<a name="morai_sim_api-infrastructure-TrafficLightStateParam"></a>

### TrafficLightStateParam
신호등 상태 설정을 위한 매개변수


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| info | [TrafficLightInfo](#morai_sim_api-infrastructure-TrafficLightInfo) |  | 신호등 정보 |
| is_impulse | [bool](#bool) |  | True : 일시적으로 신호등 color 변경, False : 영구적인 신호등 color 변경 단, 기차 신호등일 때는 의미 없음 |
| set_sibling | [bool](#bool) |  | True : tl_id와 동일한 진입로에 위치한 신호등들의 color 변경, Fasle : tl_id에 해당하는 신호등만 color 변경 |





 

 

 

 



<a name="morai_map_get_neighbor_link_param-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/map/get_neighbor_link_param.proto



<a name="morai_sim_api-map-GetNeighborLinkParam"></a>

### GetNeighborLinkParam
타겟 링크의 주변 링크 조회 
타입이 FROM 또는 TO일 때는 링크 리스트를 조회한다.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [NeighborLinkType](#morai_sim_api-map-NeighborLinkType) |  |  |
| target_link_id | [morai_sim_api.ResourceIdentifier](#morai_sim_api-ResourceIdentifier) |  |  |





 

 

 

 



<a name="morai_map_link_info-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/map/link_info.proto



<a name="morai_sim_api-map-LinkInfo"></a>

### LinkInfo



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [morai_sim_api.ResourceIdentifier](#morai_sim_api-ResourceIdentifier) |  |  |
| waypoint_idx | [int32](#int32) |  |  |





 

 

 

 



<a name="morai_map_map-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/map/map.proto


 

 

 


<a name="morai_sim_api-map-Map"></a>

### Map
지도 관련 서비스

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetMGeo | [.morai_sim_api.StringValue](#morai_sim_api-StringValue) | [MGeoData](#morai_sim_api-map-MGeoData) | MGeo 데이터를 가져옴 Extra scene map의 경우, &#34;V_EXTRA_SCENE,맵이름&#34; 으로 넣어야 한다. |
| GetNeighborLink | [GetNeighborLinkParam](#morai_sim_api-map-GetNeighborLinkParam) | [.morai_sim_api.StringList](#morai_sim_api-StringList) | 주변 링크 정보를 가져옴 성공하면 링크 아이디, 실패하면 비어있는 문자열 리스트 리턴 |
| GetVehiclesOnLink | [LinkInfo](#morai_sim_api-map-LinkInfo) | [.morai_sim_api.ObjectInfos](#morai_sim_api-ObjectInfos) | 링크에 있는 차량 정보를 가져옴 |

 



<a name="morai_map_map_enum-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/map/map_enum.proto


 


<a name="morai_sim_api-map-NeighborLinkType"></a>

### NeighborLinkType
주변 링크 타입

| Name | Number | Description |
| ---- | ------ | ----------- |
| NEIGHBORLINK_TYPE_UNSPECIFIED | 0 |  |
| NEIGHBORLINK_TYPE_LEFT | 1 |  |
| NEIGHBORLINK_TYPE_RIGHT | 2 |  |
| NEIGHBORLINK_TYPE_FROM | 3 |  |
| NEIGHBORLINK_TYPE_TO | 4 |  |


 

 

 



<a name="morai_map_mgeo_data-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/map/mgeo_data.proto



<a name="morai_sim_api-map-MGeoData"></a>

### MGeoData
MGeo 데이터


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| objects | [MGeoObject](#morai_sim_api-map-MGeoObject) | repeated |  |






<a name="morai_sim_api-map-MGeoObject"></a>

### MGeoObject



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| filename | [string](#string) |  |  |
| compressed_data | [string](#string) |  |  |





 

 

 

 



<a name="morai_scenario_scenario-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/scenario/scenario.proto


 

 

 


<a name="morai_sim_api-scenario-Scenario"></a>

### Scenario
시나리오 관련 기능을 제공하는 서비스

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| LoadMoraiScenario | [.morai_sim_api.StringValue](#morai_sim_api-StringValue) | [.morai_sim_api.Result](#morai_sim_api-Result) | MORAI SIM: Drive의 Built-in 시나리오 파일 로드 |
| CreateVehicleSpawnPoint | [CreateVehicleSpawnPointParam](#morai_sim_api-scenario-CreateVehicleSpawnPointParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Vehicle Spawn Point 생성 |
| CreatePedestrianSpawnPoint | [CreatePedestrianSpawnPointParam](#morai_sim_api-scenario-CreatePedestrianSpawnPointParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Pedestrian Spawn Point 생성 |
| EnableSpawnPoint | [EnableSpawnPointParam](#morai_sim_api-scenario-EnableSpawnPointParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Spawn Point Enable/Disable |
| CreateFrictionControlArea | [CreateFrictionControlAreaParam](#morai_sim_api-scenario-CreateFrictionControlAreaParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | 시나리오 객체 생성 |

 



<a name="morai_scenario_scenario_enum-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/scenario/scenario_enum.proto


 


<a name="morai_sim_api-scenario-DrivingParamType"></a>

### DrivingParamType


| Name | Number | Description |
| ---- | ------ | ----------- |
| VEHICLE_DRIVING_PARAM_TYPE_UNSPECIFIED | 0 |  |
| VEHICLE_DRIVING_PARAM_TYPE_CONSTANT | 1 |  |
| VEHICLE_DRIVING_PARAM_TYPE_VARIABLE | 2 |  |
| VEHICLE_DRIVING_PARAM_TYPE_END | 3 |  |



<a name="morai_sim_api-scenario-LatBiasMode"></a>

### LatBiasMode


| Name | Number | Description |
| ---- | ------ | ----------- |
| LAT_BIAS_UNSPECIFIED | 0 |  |
| LAT_BIAS_FIX | 1 | 설정 값으로 고정 |
| LAT_BIAS_RANDOM_GAUSSIAN | 2 | Gaussian distribution (zero mean, unit variance) |
| LAT_BIAS_END | 3 |  |



<a name="morai_sim_api-scenario-LengthType"></a>

### LengthType
차량 크기

| Name | Number | Description |
| ---- | ------ | ----------- |
| LENGTH_TYPE_MINI | 0 |  |
| LENGTH_TYPE_COMPACT | 1 |  |
| LENGTH_TYPE_MIDDLE_SIZE | 2 |  |
| LENGTH_TYPE_LARGE | 3 |  |



<a name="morai_sim_api-scenario-PedestrianBehavior"></a>

### PedestrianBehavior


| Name | Number | Description |
| ---- | ------ | ----------- |
| PEDESTRIAN_BEHAVIOR_UNSPECIFIED | 0 |  |
| PEDESTRIAN_BEHAVIOR_ONCE | 1 | 도착 후 그 자리에 서 있음 |
| PEDESTRIAN_BEHAVIOR_CLOSED_LOOP | 2 | 도착 후 삭제 |
| PEDESTRIAN_BEHAVIOR_REPEAT | 3 | 도착 후 처음 위치로 돌아가서 반복 |
| PEDESTRIAN_BEHAVIOR_LOOP | 4 | 처음 위치와 도착지점 사이를 반복 |
| PEDESTRIAN_BEHAVIOR_NEW_PATH | 5 | 도착 위치에서 새로운 길로 이동 |
| PEDESTRIAN_BEHAVIOR_STAND | 6 | 제 자리에 서 있음 |
| PEDESTRIAN_BEHAVIOR_END | 7 |  |



<a name="morai_sim_api-scenario-SpawnPointType"></a>

### SpawnPointType


| Name | Number | Description |
| ---- | ------ | ----------- |
| SPAWN_POINT_TYPE_UNSPECIFIED | 0 |  |
| SPAWN_POINT_TYPE_VEHICLE_SPAWN_POINT | 1 |  |
| SPAWN_POINT_TYPE_PEDESTRIAN_SPAWN_POINT | 2 |  |



<a name="morai_sim_api-scenario-VelocityType"></a>

### VelocityType


| Name | Number | Description |
| ---- | ------ | ----------- |
| VELOCITY_TYPE_UNSPECIFIED | 0 |  |
| VELOCITY_TYPE_LINKVELOCITY | 1 |  |
| VELOCITY_TYPE_CUSTOMVELOCITY | 2 |  |
| VELOCITY_TYPE_END | 3 |  |


 

 

 



<a name="morai_scenario_scenario_object-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/scenario/scenario_object.proto



<a name="morai_sim_api-scenario-CreateFrictionControlAreaParam"></a>

### CreateFrictionControlAreaParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| object_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  |  |
| transform | [morai_sim_api.Transform](#morai_sim_api-Transform) |  |  |
| object_name | [string](#string) |  |  |
| vertical_radius | [float](#float) |  |  |
| horizontal_radius | [float](#float) |  |  |
| height | [float](#float) |  |  |
| multiplier | [float](#float) |  |  |





 

 

 

 



<a name="morai_scenario_spawn_point-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/scenario/spawn_point.proto



<a name="morai_sim_api-scenario-CreatePedestrianSpawnPointParam"></a>

### CreatePedestrianSpawnPointParam
보행자 spawn point 생성을 위한 파라미터


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| spawn_point_info | [SpawnPointInfo](#morai_sim_api-scenario-SpawnPointInfo) |  |  |
| config | [PedestrianSpawnPointConfig](#morai_sim_api-scenario-PedestrianSpawnPointConfig) |  |  |






<a name="morai_sim_api-scenario-CreateVehicleSpawnPointParam"></a>

### CreateVehicleSpawnPointParam
차량 spawn point 생성을 위한 파라미터


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| spawn_point_info | [SpawnPointInfo](#morai_sim_api-scenario-SpawnPointInfo) |  |  |
| config | [VehicleSpawnPointConfig](#morai_sim_api-scenario-VehicleSpawnPointConfig) |  |  |






<a name="morai_sim_api-scenario-EnableSpawnPointParam"></a>

### EnableSpawnPointParam
spawn point 활성화 여부 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| object_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  | spawn point, pedestrian spawn point unique id |
| is_active | [bool](#bool) |  | True : enable, False : diable |






<a name="morai_sim_api-scenario-PedestrianDestinationPoint"></a>

### PedestrianDestinationPoint
보행자 목적지


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| transform | [morai_sim_api.Transform](#morai_sim_api-Transform) |  |  |
| scale | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | TODO: 여기에 반드시 스케일이 필요한지 확인 -&gt; 필요 없으면 삭제 |






<a name="morai_sim_api-scenario-PedestrianSpawnPointConfig"></a>

### PedestrianSpawnPointConfig
보행자 스폰포인트 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| pedestrian_destination_points | [PedestrianDestinationPoint](#morai_sim_api-scenario-PedestrianDestinationPoint) | repeated | 보행자 목적지 설정 |
| pedestrian_random_mode | [bool](#bool) |  | spawn random 모델 |
| select_mode | [PedestrianBehavior](#morai_sim_api-scenario-PedestrianBehavior) |  | ex) PedestrianBehavior.STAND |
| min_count | [int32](#int32) |  | 최소 spawn 수 |
| max_count | [int32](#int32) |  | 최대 spawn 수 |
| spawn_time | [float](#float) |  | spawn 주기 (Unit : Seconds?) |






<a name="morai_sim_api-scenario-SpawnPointInfo"></a>

### SpawnPointInfo
spawn point 생성 정보


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| object_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  | spawn point unique id |
| location | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | spawn point 생성 좌표 |
| model_name | [string](#string) |  | spawn할 object의 model name |
| pause | [bool](#bool) |  | pause 여부 |






<a name="morai_sim_api-scenario-VehicleSpawnPointConfig"></a>

### VehicleSpawnPointConfig
차량 스폰포인트 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| list_vehicle_length_type | [LengthType](#morai_sim_api-scenario-LengthType) | repeated | ex) LengthType.MINI |
| is_close_loop | [bool](#bool) |  | spawn 차량 주행 경로 옵션 |
| is_lane_change | [bool](#bool) |  | spawn 차량 주행 경로 옵션 |
| parameter_type | [DrivingParamType](#morai_sim_api-scenario-DrivingParamType) |  | ex) VEHICLE_DRIVING_PARAM_TYPE_CONSTANT |
| maximum_spawn_vehicle | [int32](#int32) |  | 최대 spawn 수 |
| min_spawn_period | [float](#float) |  | spawn 주기 설정 |
| max_spawn_period | [float](#float) |  | spawn 주기 설정 |
| spawn_velocity_type | [VelocityType](#morai_sim_api-scenario-VelocityType) |  | ex) VelocityType.LINKVELOCITY |
| min_spawn_velocity_custom | [float](#float) |  | spawn 차량의 초기 속도 설정 |
| max_spawn_velocity_custom | [float](#float) |  | spawn 차량의 초기 속도 설정 |
| min_spawn_velocity_link | [float](#float) |  | spawn 차량의 초기 속도 설정 |
| max_spawn_velocity_link | [float](#float) |  | spawn 차량의 초기 속도 설정 |
| desired_velocity_type | [VelocityType](#morai_sim_api-scenario-VelocityType) |  | ex) VelocityType.LINKVELOCITY |
| min_desired_velocity_custom | [float](#float) |  | spawn 차량의 목표 속도 설정 |
| max_desired_velocity_custom | [float](#float) |  | spawn 차량의 목표 속도 설정 |
| min_desired_velocity_link | [float](#float) |  | spawn 차량의 목표 속도 설정 |
| max_desired_velocity_link | [float](#float) |  | spawn 차량의 목표 속도 설정 |
| destination_obj_unique_id | [int32](#int32) |  | 목적지 unique id |
| start_link_info | [morai_sim_api.map.LinkInfo](#morai_sim_api-map-LinkInfo) |  | 주행 시작점의 link 정보 |
| end_link_info | [morai_sim_api.map.LinkInfo](#morai_sim_api-map-LinkInfo) |  | 주행 완료점의 link 정보, Target Link Index --&gt; empty 이면 NO Destination mode |
| lateral_bias_mode | [LatBiasMode](#morai_sim_api-scenario-LatBiasMode) |  | lateral bias 설정 ex) LatBiasMode.FIX |
| min_lateral_bias | [float](#float) |  | lateral bias 설정 |
| max_lateral_bias | [float](#float) |  | lateral bias 설정 |





 

 

 

 



<a name="morai_sensor_add_sensor_param-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/sensor/add_sensor_param.proto



<a name="morai_sim_api-sensor-AddSensorParam"></a>

### AddSensorParam
센서를 추가하기 위한 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| vehicle_id | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  | 센서를 추가할 차량의 아이디 |
| sensor_type | [SensorType](#morai_sim_api-sensor-SensorType) |  | 센서의 종류 |
| transform | [morai_sim_api.Transform](#morai_sim_api-Transform) |  | 센서의 위치 |






<a name="morai_sim_api-sensor-AddSensorParamList"></a>

### AddSensorParamList



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| req_list | [AddSensorParam](#morai_sim_api-sensor-AddSensorParam) | repeated |  |





 

 

 

 



<a name="morai_sensor_sensor-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/sensor/sensor.proto


 

 

 


<a name="morai_sim_api-sensor-Sensor"></a>

### Sensor
Sensor 관련 서비스

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| AddSensor | [AddSensorParam](#morai_sim_api-sensor-AddSensorParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Install the sensor on the vehicle |
| RemoveSensor | [SensorInfo](#morai_sim_api-sensor-SensorInfo) | [.morai_sim_api.Result](#morai_sim_api-Result) | Remove the sensors installed on the vehicle |
| SetSensorSetting | [SensorSetting](#morai_sim_api-sensor-SensorSetting) | [.morai_sim_api.Result](#morai_sim_api-Result) | set sensor setting (GT sensor only) |
| GetSensorData | [SensorInfo](#morai_sim_api-sensor-SensorInfo) | [SensorData](#morai_sim_api-sensor-SensorData) | get sensor setting info (GT Sensor only) |
| SaveSensorData | [SensorDataSaveConfig](#morai_sim_api-sensor-SensorDataSaveConfig) | [.morai_sim_api.Result](#morai_sim_api-Result) | Save all sensor settings to a file |
| LoadSensorFile | [.morai_sim_api.StringValue](#morai_sim_api-StringValue) | [.morai_sim_api.Result](#morai_sim_api-Result) | Load a preset sensor setup file |
| GetSensorInfos | [.morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) | [SensorInfos](#morai_sim_api-sensor-SensorInfos) | List of Sensors installed on the vehicle |
| SetSensorCaptureMode | [SensorCaptureModeParam](#morai_sim_api-sensor-SensorCaptureModeParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Turn on sensor capture mode |
| GetSensorCaptureMode | [.morai_sim_api.ObjectIdentifier](#morai_sim_api-ObjectIdentifier) | [.morai_sim_api.Result](#morai_sim_api-Result) | Get sens |

 



<a name="morai_sensor_sensor_data-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/sensor/sensor_data.proto



<a name="morai_sim_api-sensor-GroundTruth"></a>

### GroundTruth
GroundTruth 센서의 데이터로, MORAI SIM의 오브젝트 상태로 구성되어 있음


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| data | [ObjectStatus](#morai_sim_api-sensor-ObjectStatus) | repeated |  |






<a name="morai_sim_api-sensor-ObjectStatus"></a>

### ObjectStatus
오브젝트 상태


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [morai_sim_api.ObjectIdentifier](#morai_sim_api-ObjectIdentifier) |  | 오브젝트의 아이디 |
| type | [int32](#int32) |  | 오브젝트의 종류 (Enum 값이 있어야 할 것 같다.) |
| name | [string](#string) |  | 오브젝트의 이름 |
| heading | [double](#double) |  | 오브젝트의 방향 (Unit: deg?) |
| position | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | 오브젝트의 위치 |
| acceleration | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | 오브젝트의 가속도 |
| velocity | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | 오브젝트의 속도 |
| size | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | 오브젝트의 크기 |






<a name="morai_sim_api-sensor-SensorData"></a>

### SensorData
센서 데이터


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sensor_info | [SensorInfo](#morai_sim_api-sensor-SensorInfo) |  | 센서의 정보 |
| ground_truth | [GroundTruth](#morai_sim_api-sensor-GroundTruth) |  |  |





 

 

 

 



<a name="morai_sensor_sensor_data_save_config-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/sensor/sensor_data_save_config.proto



<a name="morai_sim_api-sensor-SensorDataSaveConfig"></a>

### SensorDataSaveConfig
MORAI SIM 의 센서 데이터 저장 기능을 이용해 센서 데이터를 저장하기 위한 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| is_custom_file_name | [bool](#bool) |  |  |
| custom_file_name | [string](#string) |  |  |
| file_dir | [string](#string) |  |  |





 

 

 

 



<a name="morai_sensor_sensor_enum-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/sensor/sensor_enum.proto


 


<a name="morai_sim_api-sensor-GTObstacleObjType"></a>

### GTObstacleObjType


| Name | Number | Description |
| ---- | ------ | ----------- |
| GT_OBSTACLE_OBJ_INKNOWN | 0 |  |
| GT_OBSTACLE_OBJ_VEHICLE | 1 |  |
| GT_OBSTACLE_OBJ_PEDESTRIAN | 2 |  |
| GT_OBSTACLE_OBJ_EGOVEHICLE | 3 |  |
| GT_OBSTACLE_OBJ_OBSTACLE | 4 |  |
| GT_OBSTACLE_OBJ_SPAWNPOINT | 5 |  |
| GT_OBSTACLE_OBJ_MOVINGOBJECT | 6 |  |
| GT_OBSTACLE_OBJ_EXTRAOBSTACLE | 7 |  |
| GT_OBSTACLE_OBJ_SSAFYSPAWNPOINT | 8 |  |
| GT_OBSTACLE_OBJ_DESTINATIONPOINT | 9 |  |
| GT_OBSTACLE_OBJ_STOPOVERPOINT | 10 |  |
| GT_OBSTACLE_OBJ_PEDSPAWNPOINT | 11 |  |
| GT_OBSTACLE_OBJ_SHADEDAREA | 12 |  |
| GT_OBSTACLE_OBJ_MAPOBJECT | 13 |  |
| GT_OBSTACL_OBJ_MAX | 14 |  |



<a name="morai_sim_api-sensor-GTShapeType"></a>

### GTShapeType


| Name | Number | Description |
| ---- | ------ | ----------- |
| GT_SHAPE_UNSPECIFIED | 0 |  |
| GT_SHAPE_CYLINDER | 1 |  |
| GT_SHAPE_CONE | 2 |  |
| GT_SHAPE_END | 3 |  |



<a name="morai_sim_api-sensor-SensorType"></a>

### SensorType


| Name | Number | Description |
| ---- | ------ | ----------- |
| SENSOR_TYPE_UNSPECIFIED | 0 |  |
| SENSOR_TYPE_CAMERA | 1 |  |
| SENSOR_TYPE_LIDAR3D | 2 |  |
| SENSOR_TYPE_LIDAR2D | 3 |  |
| SENSOR_TYPE_GPS | 4 |  |
| SENSOR_TYPE_IMU | 5 |  |
| SENSOR_TYPE_RADAR | 6 |  |
| SENSOR_TYPE_ULTRASONIC | 7 |  |
| SENSOR_TYPE_GROUNDTRUTH | 8 |  |
| SENSOR_TYPE_END | 9 |  |


 

 

 



<a name="morai_sensor_sensor_info-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/sensor/sensor_info.proto



<a name="morai_sim_api-sensor-SensorInfo"></a>

### SensorInfo
센서 정보


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| vehicle_info | [morai_sim_api.ObjectInfo](#morai_sim_api-ObjectInfo) |  | 센서가 붙어있는 차량의 정보 |
| sensor_id | [morai_sim_api.ResourceIdentifier](#morai_sim_api-ResourceIdentifier) |  | 센서의 아이디 |
| sensor_type | [SensorType](#morai_sim_api-sensor-SensorType) |  | 센서 종류 |






<a name="morai_sim_api-sensor-SensorInfos"></a>

### SensorInfos
센서 정보 리스트


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| values | [SensorInfo](#morai_sim_api-sensor-SensorInfo) | repeated |  |





 

 

 

 



<a name="morai_sensor_sensor_settings-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/sensor/sensor_settings.proto



<a name="morai_sim_api-sensor-GTConeSetting"></a>

### GTConeSetting



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| segments | [int32](#int32) |  |  |
| vertical_fov | [float](#float) |  |  |
| horizontal_fov | [float](#float) |  |  |
| range_min | [float](#float) |  |  |
| range_max | [float](#float) |  |  |
| resolution | [int32](#int32) |  |  |






<a name="morai_sim_api-sensor-GTCylinderSetting"></a>

### GTCylinderSetting



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| segments | [int32](#int32) |  |  |
| vertical_fov | [float](#float) |  |  |
| range | [float](#float) |  |  |






<a name="morai_sim_api-sensor-GroundTruthSensorSetting"></a>

### GroundTruthSensorSetting
GroundTruth 센서 설정을 위한 값


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| shape_type | [GTShapeType](#morai_sim_api-sensor-GTShapeType) |  |  |
| cylinder_setting | [GTCylinderSetting](#morai_sim_api-sensor-GTCylinderSetting) |  |  |
| cone_setting | [GTConeSetting](#morai_sim_api-sensor-GTConeSetting) |  |  |
| filter | [GTObstacleObjType](#morai_sim_api-sensor-GTObstacleObjType) | repeated |  |
| max_count | [int32](#int32) |  |  |
| viz_range | [bool](#bool) |  |  |






<a name="morai_sim_api-sensor-SensorCaptureModeParam"></a>

### SensorCaptureModeParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sensor_id | [morai_sim_api.ObjectIdentifier](#morai_sim_api-ObjectIdentifier) |  |  |
| is_sensor_capture_mode_on | [bool](#bool) |  |  |






<a name="morai_sim_api-sensor-SensorSetting"></a>

### SensorSetting
센서 설정을 위한 설정 값


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sensor_info | [SensorInfo](#morai_sim_api-sensor-SensorInfo) |  |  |
| gt_sensor | [GroundTruthSensorSetting](#morai_sim_api-sensor-GroundTruthSensorSetting) |  |  |






<a name="morai_sim_api-sensor-SensorSettingList"></a>

### SensorSettingList



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| settings | [SensorSetting](#morai_sim_api-sensor-SensorSetting) | repeated |  |





 

 

 

 



<a name="morai_simulation_resim-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/simulation/resim.proto



<a name="morai_sim_api-simulation-ResimRecordParam"></a>

### ResimRecordParam
시뮬레이션을 시작하기 위해 필요한 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| status | [ResimRecordStatusType](#morai_sim_api-simulation-ResimRecordStatusType) |  |  |
| interval | [int32](#int32) |  |  |
| filepath | [string](#string) |  |  |






<a name="morai_sim_api-simulation-ResimRecordStatusParam"></a>

### ResimRecordStatusParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| status | [ResimRecordStatusType](#morai_sim_api-simulation-ResimRecordStatusType) |  |  |






<a name="morai_sim_api-simulation-ResimReplayInitParam"></a>

### ResimReplayInitParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| weather_list | [string](#string) | repeated |  |
| time_list | [int64](#int64) | repeated |  |
| scenario_file_path | [string](#string) |  |  |
| resim_file_Path | [string](#string) |  |  |
| save_sensor_file_path | [string](#string) |  |  |






<a name="morai_sim_api-simulation-ResimReplayParam"></a>

### ResimReplayParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| filepath | [string](#string) |  |  |
| frame_range | [string](#string) |  |  |






<a name="morai_sim_api-simulation-ResimReplayRangeParam"></a>

### ResimReplayRangeParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| start | [int32](#int32) |  |  |
| end | [int32](#int32) |  |  |






<a name="morai_sim_api-simulation-ResimReplayStatusParam"></a>

### ResimReplayStatusParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| frame_number | [int32](#int32) |  |  |
| replay_status | [ResimReplayStatusType](#morai_sim_api-simulation-ResimReplayStatusType) |  |  |





 

 

 

 



<a name="morai_simulation_simulation-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/simulation/simulation.proto


 

 

 


<a name="morai_sim_api-simulation-Simulation"></a>

### Simulation
시뮬레이션 시 사용하는 서비스

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| Start | [StartParam](#morai_sim_api-simulation-StartParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | 시뮬레이션 시작 |
| Stop | [.morai_sim_api.StringValue](#morai_sim_api-StringValue) | [.morai_sim_api.Result](#morai_sim_api-Result) | 시뮬레이션 종료 client_key 값으로 생성된 차량을 삭제함 |
| Pause | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.Result](#morai_sim_api-Result) | 시뮬레이션 일시 정지 |
| Resume | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.Result](#morai_sim_api-Result) | 시뮬레이션 재개 |
| GetSynchronousMode | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [SyncMode](#morai_sim_api-simulation-SyncMode) | 시뮬레이션 모드 조회 |
| SetSynchronousMode | [SyncMode](#morai_sim_api-simulation-SyncMode) | [.morai_sim_api.Result](#morai_sim_api-Result) | 시뮬레이션 모드 설정 |
| Tick | [.morai_sim_api.Int32Value](#morai_sim_api-Int32Value) | [SyncTimestamp](#morai_sim_api-simulation-SyncTimestamp) | 동기 모드일 때 설정한 횟수만큼 Tick 진행 unit : tick count response : frame index |
| WaitForTick | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.Int64Value](#morai_sim_api-Int64Value) | 비동기 모드일 때 사용하는 rpc로 다음 틱이 돌아오면 리턴 response : timestamp (msec) |
| SetSimulationMode | [SimulationModeParam](#morai_sim_api-simulation-SimulationModeParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Simulation Mode setting // 1. Normal, 2. Scenario runner, 3. Datagen, 4..... |
| SetResimRecordMode | [ResimRecordParam](#morai_sim_api-simulation-ResimRecordParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | Resim Record |
| GetResimRecordStatus | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [ResimRecordStatusParam](#morai_sim_api-simulation-ResimRecordStatusParam) |  |
| ResimReplayInit | [ResimReplayInitParam](#morai_sim_api-simulation-ResimReplayInitParam) | [.morai_sim_api.Result](#morai_sim_api-Result) |  |
| ResimReplayStart | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.Result](#morai_sim_api-Result) |  |
| GetResimReplayStatus | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [ResimReplayStatusParam](#morai_sim_api-simulation-ResimReplayStatusParam) |  |
| AddResimReplayRange | [ResimReplayRangeParam](#morai_sim_api-simulation-ResimReplayRangeParam) | [.morai_sim_api.Result](#morai_sim_api-Result) |  |
| SendMessage | [SendMessageParam](#morai_sim_api-simulation-SendMessageParam) | [.morai_sim_api.Result](#morai_sim_api-Result) | General message |

 



<a name="morai_simulation_simulation_enum-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/simulation/simulation_enum.proto


 


<a name="morai_sim_api-simulation-ResimRecordStatusType"></a>

### ResimRecordStatusType


| Name | Number | Description |
| ---- | ------ | ----------- |
| RESIM_RECORD_STATUS_INIT | 0 |  |
| RESIM_RECORD_STATUS_START | 1 |  |
| RESIM_RECORD_STATUS_STOP | 2 |  |



<a name="morai_sim_api-simulation-ResimReplayStatusType"></a>

### ResimReplayStatusType


| Name | Number | Description |
| ---- | ------ | ----------- |
| RESIM_REPLAY_STATUS_INIT | 0 |  |
| RESIM_REPLAY_STATUS_RUN | 1 |  |
| RESIM_REPLAY_STATUS_DONE | 2 |  |
| RESIM_REPLAY_STATUS_ERROR | 3 |  |



<a name="morai_sim_api-simulation-SimulationModeType"></a>

### SimulationModeType


| Name | Number | Description |
| ---- | ------ | ----------- |
| SIMULATION_MODE_TYPE_NORMAL | 0 |  |
| SIMULATION_MODE_TYPE_SCENARIO_RUNNER | 1 |  |
| SIMULATION_MODE_TYPE_DATAGEN | 2 |  |



<a name="morai_sim_api-simulation-SyncModeType"></a>

### SyncModeType


| Name | Number | Description |
| ---- | ------ | ----------- |
| SYNC_MODE_TYPE_UNSPECIFIED | 0 |  |
| SYNC_MODE_TYPE_TIME_MANAGEMENT | 1 |  |
| SYNC_MODE_TYPE_SYNCHRONOUS | 2 |  |


 

 

 



<a name="morai_simulation_start_param-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/simulation/start_param.proto



<a name="morai_sim_api-simulation-MapAndVehicle"></a>

### MapAndVehicle
시뮬레이션 할 맵과 Ego 차량 선택


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| map_name | [string](#string) |  | 맵 이름 |
| ego_vehicle_model | [string](#string) |  | Ego 차량의 모델 명 |






<a name="morai_sim_api-simulation-SendMessageParam"></a>

### SendMessageParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [uint32](#uint32) |  |  |
| message | [string](#string) |  |  |






<a name="morai_sim_api-simulation-SimulationModeParam"></a>

### SimulationModeParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [SimulationModeType](#morai_sim_api-simulation-SimulationModeType) |  | 1. Normal, 2. Scenario runner, 3. Datagen, 4..... |






<a name="morai_sim_api-simulation-SimulationSettings"></a>

### SimulationSettings
시뮬레이션 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| morai_scenario_filename | [string](#string) |  | MORAI SIM 의 시나리오 파일 이름 |
| sensor_setting_filename | [string](#string) |  | 센서 설정 파일 이름 |






<a name="morai_sim_api-simulation-StartParam"></a>

### StartParam
시뮬레이션을 시작하기 위해 필요한 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| map_and_vehicle | [MapAndVehicle](#morai_sim_api-simulation-MapAndVehicle) |  | 시뮬레이션을 진행할 지도와 Ego차량 설정 |
| ego_setting | [morai_sim_api.actor.EgoSetting](#morai_sim_api-actor-EgoSetting) |  | Ego 차량의 label, id 설정 |
| ego_transform | [morai_sim_api.Transform](#morai_sim_api-Transform) |  | Ego 차량의 transform 설정 |
| ego_cruise_setting | [morai_sim_api.actor.EgoCruiseControl](#morai_sim_api-actor-EgoCruiseControl) |  | Ego 차량의 cruise 설정 |
| mode | [SyncMode](#morai_sim_api-simulation-SyncMode) |  | Synchronous 모드 설정 |
| simulation_settings | [SimulationSettings](#morai_sim_api-simulation-SimulationSettings) |  | 시뮬레이션 설정 (시나리오, 센서 설정) |
| client_key | [string](#string) |  | Client에서 생성한 임의의 문자열로, 이 문자열로 생성한 Actor를 삭제한다. |





 

 

 

 



<a name="morai_simulation_sync_mode-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/simulation/sync_mode.proto



<a name="morai_sim_api-simulation-SyncMode"></a>

### SyncMode
MORAI SIM의 Synchronous 모드


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [SyncModeType](#morai_sim_api-simulation-SyncModeType) |  |  |
| tick_period | [int32](#int32) |  | 단위는 msec이며 범위는 1~100 |






<a name="morai_sim_api-simulation-SyncTimestamp"></a>

### SyncTimestamp
Synchronous 모드에서 사용하는 timestamp


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| frame_count | [uint64](#uint64) |  |  |
| elapsed_time | [int64](#int64) |  |  |





 

 

 

 



<a name="morai_simulator_available_object-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/simulator/available_object.proto



<a name="morai_sim_api-simualtor-AvailableObject"></a>

### AvailableObject
List of Available Object for the user account info


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ego_vehicle | [string](#string) | repeated |  |
| surround_vehicle | [string](#string) | repeated |  |
| pedestrian | [string](#string) | repeated |  |
| obstacle | [string](#string) | repeated |  |
| spawn_point | [string](#string) | repeated |  |
| map_object | [string](#string) | repeated |  |





 

 

 

 



<a name="morai_simulator_category_obstacles-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/simulator/category_obstacles.proto



<a name="morai_sim_api-simualtor-CategoryObstacles"></a>

### CategoryObstacles



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| vehicle | [bool](#bool) |  |  |
| pedestrian | [bool](#bool) |  |  |
| obstacle | [bool](#bool) |  |  |
| spawn_point | [bool](#bool) |  |  |
| map_object | [bool](#bool) |  |  |





 

 

 

 



<a name="morai_simulator_rendering-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/simulator/rendering.proto



<a name="morai_sim_api-simualtor-RenderingMode"></a>

### RenderingMode
MORAI SIM의 렌더링 설정


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| enable | [bool](#bool) |  | Rendering mode 활성화 여부 |
| size | [WindowSize](#morai_sim_api-simualtor-WindowSize) |  | None이 아니면, 설정한 사이즈로 MORAI SIM window 크기를 조정한다. |






<a name="morai_sim_api-simualtor-WindowSize"></a>

### WindowSize



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| width | [int32](#int32) |  |  |
| height | [int32](#int32) |  |  |





 

 

 

 



<a name="morai_simulator_simulator-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/simulator/simulator.proto


 

 

 


<a name="morai_sim_api-simualtor-Simulator"></a>

### Simulator
MORAI SIM의 정보 확인을 위한 서비스

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetSimulatorVersion | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.StringValue](#morai_sim_api-StringValue) | 시뮬레이터 버전 확인 |
| GetTimestamp | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.Int64Value](#morai_sim_api-Int64Value) | 시뮬레이터의 Timestamp 확인 |
| GetAvailableMaps | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.StringList](#morai_sim_api-StringList) | 현재 사용자가 사용 가능한 맵 리스트 조회 |
| GetAvailableObject | [CategoryObstacles](#morai_sim_api-simualtor-CategoryObstacles) | [AvailableObject](#morai_sim_api-simualtor-AvailableObject) | Get Available Object matched to the user account info |
| GetDataPath | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.StringValue](#morai_sim_api-StringValue) | 데이터 저장 경로 획득 |
| SetRenderingMode | [RenderingMode](#morai_sim_api-simualtor-RenderingMode) | [.morai_sim_api.Result](#morai_sim_api-Result) | 랜더링 모드 변경 |
| CheckLatency | [.morai_sim_api.Empty](#morai_sim_api-Empty) | [.morai_sim_api.Empty](#morai_sim_api-Empty) | latency check |

 



<a name="morai_util_raycast-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/util/raycast.proto



<a name="morai_sim_api-util-RaycastParam"></a>

### RaycastParam



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| source | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | source 위치 |
| target | [morai_sim_api.Vector3](#morai_sim_api-Vector3) |  | target 위치 |
| max_dist | [float](#float) |  | 최대 길이 |





 

 

 

 



<a name="morai_util_util-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## morai/util/util.proto


 

 

 


<a name="morai_sim_api-util-Util"></a>

### Util
시뮬레이션 시 사용하는 서비스

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| RayCast | [RaycastParam](#morai_sim_api-util-RaycastParam) | [.morai_sim_api.FloatValue](#morai_sim_api-FloatValue) | Raycast response : hit distance (meter). if failed, return -1 |

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |

