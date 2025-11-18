# Navigation and Celestial Systems Integration

This document provides guidance on integrating navigation systems, including star trackers and celestial navigation capabilities, into F Prime applications.

## Overview

F Prime is a general-purpose flight software framework that provides the infrastructure for commanding, telemetry, scheduling, and communication. However, F Prime does not include built-in navigation, star tracker, or celestial navigation components. This design philosophy allows F Prime to remain flexible and adaptable to various mission requirements.

Navigation systems, including Guidance, Navigation, and Control (GNC) or Attitude Determination and Control Systems (ADCS), must be implemented as custom components or integrated from external libraries.

## Navigation System Architecture

When integrating navigation capabilities into an F Prime application, consider the following architectural components:

### 1. Sensor Components

Sensor components interface with hardware devices that provide navigation-related data:

#### Star Tracker Components
Star trackers are optical devices that identify star patterns to determine spacecraft attitude. A star tracker component would typically:

- **Interface with hardware**: Communicate with the star tracker device (via SPI, I2C, UART, or other protocols)
- **Process star data**: Receive and parse star identification and attitude quaternion data
- **Publish telemetry**: Report attitude quaternions, star catalog matches, and device status
- **Handle commands**: Configure tracking parameters, exposure settings, and calibration
- **Report events**: Log successful star acquisitions, lost track events, and errors

**Example FPP Interface:**
```fpp
module Navigation {

    @ Star tracker component for attitude determination
    active component StarTracker {

        # ----------------------------------------------------------------------
        # General ports
        # ----------------------------------------------------------------------

        @ Port for receiving data from star tracker device
        sync input port spiRead: Drv.SpiReadWrite

        @ Port for sending commands to star tracker device
        output port spiWrite: Drv.SpiReadWrite

        @ Scheduled port for periodic star tracker polling
        sync input port schedIn: Svc.Sched

        # ----------------------------------------------------------------------
        # Special ports
        # ----------------------------------------------------------------------

        @ Command receive port
        command recv port cmdIn

        @ Command registration port
        command reg port cmdRegOut

        @ Command response port
        command resp port cmdResponseOut

        @ Event port
        event port eventOut

        @ Telemetry port
        telemetry port tlmOut

        @ Text event port
        text event port textEventOut

        @ Time get port
        time get port timeGetOut

        @ Parameter get port
        param get port prmGetOut

        @ Parameter set port
        param set port prmSetOut

        # ----------------------------------------------------------------------
        # Commands
        # ----------------------------------------------------------------------

        @ Enable star tracker
        async command ENABLE()

        @ Disable star tracker
        async command DISABLE()

        @ Set exposure time in milliseconds
        async command SET_EXPOSURE(
            exposureMs: U32 @< Exposure time in milliseconds
        )

        @ Trigger manual star acquisition
        async command TRIGGER_ACQUISITION()

        # ----------------------------------------------------------------------
        # Telemetry
        # ----------------------------------------------------------------------

        @ Attitude quaternion q0 (scalar component)
        telemetry ATTITUDE_Q0: F64

        @ Attitude quaternion q1 (x component)
        telemetry ATTITUDE_Q1: F64

        @ Attitude quaternion q2 (y component)
        telemetry ATTITUDE_Q2: F64

        @ Attitude quaternion q3 (z component)
        telemetry ATTITUDE_Q3: F64

        @ Number of stars tracked
        telemetry STARS_TRACKED: U32

        @ Star tracker temperature in Celsius
        telemetry TEMPERATURE: F32

        @ Star tracker operational status
        telemetry STATUS: U32

        # ----------------------------------------------------------------------
        # Events
        # ----------------------------------------------------------------------

        @ Star tracker enabled
        event STAR_TRACKER_ENABLED() \
            severity activity high \
            format "Star tracker enabled"

        @ Star tracker disabled
        event STAR_TRACKER_DISABLED() \
            severity activity high \
            format "Star tracker disabled"

        @ Lost star track
        event LOST_TRACK() \
            severity warning high \
            format "Star tracker lost track"

        @ Star acquisition successful
        event STARS_ACQUIRED(
            numStars: U32 @< Number of stars acquired
        ) \
            severity activity low \
            format "Acquired {} stars"

        @ Star tracker error
        event STAR_TRACKER_ERROR(
            errorCode: U32 @< Error code from device
        ) \
            severity warning high \
            format "Star tracker error: 0x{x}"

        # ----------------------------------------------------------------------
        # Parameters
        # ----------------------------------------------------------------------

        @ Minimum number of stars required for valid solution
        param MIN_STARS: U32 default 3

        @ Maximum exposure time in milliseconds
        param MAX_EXPOSURE_MS: U32 default 1000

        @ Star tracker update rate in Hz
        param UPDATE_RATE_HZ: F32 default 10.0

    }

}
```

#### Inertial Measurement Unit (IMU) Components
IMU components provide gyroscope and accelerometer data for attitude propagation and dead reckoning:

- **Read sensor data**: Angular rates from gyroscopes, linear accelerations from accelerometers
- **Apply calibration**: Bias removal, scale factor correction, temperature compensation
- **Publish telemetry**: Raw and calibrated sensor readings
- **Monitor health**: Detect sensor failures, out-of-range conditions

#### GPS/GNSS Components
For missions with GPS availability, a GPS component would:

- **Interface with receiver**: Parse NMEA or binary GPS protocols
- **Extract position data**: Latitude, longitude, altitude, time
- **Compute velocity**: Ground speed, heading, vertical rate
- **Assess quality**: Satellite count, HDOP/VDOP, fix type
- **Publish telemetry**: Position, velocity, time, and quality metrics

### 2. Navigation Algorithm Components

Navigation algorithm components process sensor data to estimate position and attitude:

#### Attitude Determination Component
Combines data from multiple sensors (star tracker, IMU, sun sensors, magnetometers) to determine spacecraft orientation:

- **Sensor fusion**: Implements Kalman filtering or complementary filtering
- **Attitude representation**: Quaternions, Euler angles, or direction cosine matrices
- **Covariance estimation**: Provides uncertainty bounds on attitude estimate
- **Mode management**: Handles different operational modes (sun-safe, nominal, science)

**Example Architecture:**
```
IMU →
StarTracker → AttitudeDetermination → AttitudeEstimate → GuidanceControl
SunSensor →
```

#### Position Determination Component
Estimates spacecraft position using:

- **Orbit propagation**: Numerical integration of equations of motion
- **GPS measurements**: When available
- **Ground station ranging**: For deep space missions
- **Optical navigation**: Using celestial body imaging
- **Sensor fusion**: Combining multiple measurement sources

#### Celestial Navigation Component
For deep space missions, celestial navigation uses observations of known celestial bodies:

- **Star sighting processing**: Analyzes star tracker observations
- **Planet/Moon imaging**: Uses optical navigation techniques
- **Horizon detection**: Extracts limb information from body images
- **Position triangulation**: Computes position from multiple observations
- **Integration with orbit determination**: Updates position estimates

### 3. Guidance and Control Components

These components use navigation estimates to control spacecraft orientation and trajectory:

#### Attitude Control Component
- **Reference generation**: Computes desired attitude based on mission mode
- **Control laws**: PID, LQR, or other control algorithms
- **Actuator commands**: Generates commands for reaction wheels, thrusters, or magnetorquers
- **Rate limiting**: Ensures safe slew rates

#### Trajectory Control Component
- **Path planning**: Computes desired trajectory
- **Maneuver planning**: Plans delta-V burns
- **Execution monitoring**: Verifies maneuver execution
- **Abort handling**: Manages contingency scenarios

## Integration Patterns

### Driver-Manager-Application Pattern

For navigation systems, use the standard F Prime pattern:

1. **Driver Component**: Low-level hardware interface (e.g., SPI driver for star tracker)
2. **Manager Component**: Device-specific logic (e.g., star tracker protocol handling)
3. **Application Component**: High-level navigation algorithms (e.g., attitude estimation)

**Example:**
```
[SpiDriver] ← [StarTrackerDriver] ← [StarTrackerManager] ← [AttitudeEstimator]
```

### Rate Group Integration

Navigation components typically run at specific rates:

- **Sensor reading**: 10-100 Hz (fast rate group)
- **Filter updates**: 1-10 Hz (medium rate group)
- **Telemetry downlink**: 0.1-1 Hz (slow rate group)

**Example Rate Group Configuration:**
```fpp
instance rateGroup100Hz: Svc.ActiveRateGroup base id 0x0100 \
{
    phase Fpp.ToCpp.Phases.configComponents """
    NATIVE_INT_TYPE context[] = { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 };
    """

    phase Fpp.ToCpp.Phases.configComponents """
    rateGroup100Hz.configure(
        ConfigObjects::rateGroup100HzContext,
        FW_NUM_ARRAY_ELEMENTS(ConfigObjects::rateGroup100HzContext)
    );
    """
}

# Connect IMU to fast rate group
connections RateGroups {
    rateGroup100Hz.RateGroupMemberOut[0] -> imu.schedIn
}

instance rateGroup10Hz: Svc.ActiveRateGroup base id 0x0200

# Connect attitude estimator to medium rate group
connections RateGroups {
    rateGroup10Hz.RateGroupMemberOut[0] -> attitudeEstimator.schedIn
}
```

### Data Flow Pattern

Navigation data typically flows through the system as follows:

1. **Sensor drivers** read hardware at high rate
2. **Sensor managers** process and calibrate data
3. **Estimators** fuse sensor data using filtering algorithms
4. **Controllers** use estimates to generate actuator commands
5. **Telemetry** reports estimates and health to ground

### Port Types for Navigation Data

Define custom port types for navigation data exchange:

**Example FPP Port Definitions:**
```fpp
module Navigation {

    @ Attitude quaternion data
    struct AttitudeQuaternion {
        q0: F64 @< Scalar component
        q1: F64 @< X component
        q2: F64 @< Y component
        q3: F64 @< Z component
        timestamp: Fw.Time @< Measurement time
        valid: bool @< Validity flag
    }

    @ Angular rate data from IMU
    struct AngularRate {
        wx: F64 @< Angular rate about X axis (rad/s)
        wy: F64 @< Angular rate about Y axis (rad/s)
        wz: F64 @< Angular rate about Z axis (rad/s)
        timestamp: Fw.Time @< Measurement time
        valid: bool @< Validity flag
    }

    @ Position and velocity state
    struct PositionVelocity {
        x: F64 @< X position (m)
        y: F64 @< Y position (m)
        z: F64 @< Z position (m)
        vx: F64 @< X velocity (m/s)
        vy: F64 @< Y velocity (m/s)
        vz: F64 @< Z velocity (m/s)
        frame: string size 32 @< Reference frame identifier
        timestamp: Fw.Time @< State time
        valid: bool @< Validity flag
    }

    @ Port for passing attitude quaternion data
    port AttitudePort(
        ref attitude: AttitudeQuaternion @< Attitude data
    )

    @ Port for passing angular rate data
    port AngularRatePort(
        ref angularRate: AngularRate @< Angular rate data
    )

    @ Port for passing position/velocity state
    port StatePort(
        ref state: PositionVelocity @< Position and velocity state
    )

}
```

## External Library Integration

Many navigation algorithms are available in external libraries. To integrate them:

### 1. Create Wrapper Components

Create F Prime components that wrap external navigation libraries:

```cpp
// StarTrackerAlgorithm.hpp
#include <Fw/Types/BasicTypes.hpp>
#include <external/star_tracker_lib.h> // External library

namespace Navigation {

class StarTrackerAlgorithm {
public:
    StarTrackerAlgorithm();
    ~StarTrackerAlgorithm();

    // Wrapper methods
    bool processImage(const U8* imageData, U32 imageSize);
    bool getAttitude(F64& q0, F64& q1, F64& q2, F64& q3);
    U32 getStarsIdentified();

private:
    StarTrackerLib::Tracker* m_tracker; // External library object
    bool m_initialized;
};

} // namespace Navigation
```

### 2. Build System Integration

Update CMakeLists.txt to link external libraries:

```cmake
# In your component's CMakeLists.txt
add_fprime_subdirectory("${CMAKE_CURRENT_LIST_DIR}/StarTracker/")

# Link external navigation library
target_link_libraries(
    Navigation_StarTracker
    PRIVATE
    star_tracker_lib  # External library
)

# Include external headers
target_include_directories(
    Navigation_StarTracker
    PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}/external/include
)
```

### 3. Unit Testing

Test wrapper components independently from hardware:

```cpp
// StarTrackerTester.cpp
#include "gtest/gtest.h"
#include "Navigation/StarTracker/StarTracker.hpp"

class StarTrackerTest : public ::testing::Test {
protected:
    void SetUp() override {
        // Initialize test harness
    }

    void TearDown() override {
        // Cleanup
    }
};

TEST_F(StarTrackerTest, AttitudeComputation) {
    // Test attitude computation with synthetic star data
    // Verify quaternion normalization
    // Verify event reporting
}

TEST_F(StarTrackerTest, LostTrack) {
    // Test lost track scenario
    // Verify event reporting
    // Verify telemetry
}
```

## Example: Integrating a Star Tracker

Here's a complete example of integrating a hypothetical star tracker into an F Prime application:

### Step 1: Create Component Directory Structure

```
MyApp/
  Navigation/
    StarTracker/
      StarTracker.fpp          # Component definition
      StarTracker.hpp          # C++ header
      StarTracker.cpp          # C++ implementation
      CMakeLists.txt           # Build configuration
      docs/
        sdd.md                 # Software design document
      test/
        ut/
          StarTrackerTester.cpp
          StarTrackerTester.hpp
          TestMain.cpp
```

### Step 2: Define Component Interface (StarTracker.fpp)

See the FPP example in the "Star Tracker Components" section above.

### Step 3: Implement Component Logic (StarTracker.cpp)

```cpp
#include <Navigation/StarTracker/StarTracker.hpp>
#include <Fw/Types/Assert.hpp>

namespace Navigation {

StarTracker::StarTracker(const char* const compName) :
    StarTrackerComponentBase(compName),
    m_enabled(false),
    m_exposureMs(100),
    m_starsTracked(0)
{
    // Initialize star tracker
}

StarTracker::~StarTracker() {
    // Cleanup
}

void StarTracker::schedIn_handler(
    NATIVE_INT_TYPE portNum,
    NATIVE_UINT_TYPE context
) {
    if (!m_enabled) {
        return;
    }

    // Read data from star tracker hardware
    U8 buffer[256];
    Drv::SpiStatus status = this->spiRead_out(0, buffer, sizeof(buffer));

    if (status != Drv::SPI_OK) {
        this->log_WARNING_HI_STAR_TRACKER_ERROR(status);
        return;
    }

    // Parse attitude quaternion from buffer
    F64 q0, q1, q2, q3;
    U32 numStars;
    if (parseStarTrackerData(buffer, q0, q1, q2, q3, numStars)) {
        // Update telemetry
        this->tlmWrite_ATTITUDE_Q0(q0);
        this->tlmWrite_ATTITUDE_Q1(q1);
        this->tlmWrite_ATTITUDE_Q2(q2);
        this->tlmWrite_ATTITUDE_Q3(q3);
        this->tlmWrite_STARS_TRACKED(numStars);

        // Check for lost track
        if (numStars < this->paramGet_MIN_STARS()) {
            this->log_WARNING_HI_LOST_TRACK();
        } else if (numStars != m_starsTracked) {
            this->log_ACTIVITY_LO_STARS_ACQUIRED(numStars);
        }

        m_starsTracked = numStars;
    }
}

void StarTracker::ENABLE_cmdHandler(
    FwOpcodeType opCode,
    U32 cmdSeq
) {
    m_enabled = true;
    this->log_ACTIVITY_HI_STAR_TRACKER_ENABLED();
    this->cmdResponse_out(opCode, cmdSeq, Fw::CmdResponse::OK);
}

void StarTracker::DISABLE_cmdHandler(
    FwOpcodeType opCode,
    U32 cmdSeq
) {
    m_enabled = false;
    this->log_ACTIVITY_HI_STAR_TRACKER_DISABLED();
    this->cmdResponse_out(opCode, cmdSeq, Fw::CmdResponse::OK);
}

void StarTracker::SET_EXPOSURE_cmdHandler(
    FwOpcodeType opCode,
    U32 cmdSeq,
    U32 exposureMs
) {
    if (exposureMs > this->paramGet_MAX_EXPOSURE_MS()) {
        this->cmdResponse_out(opCode, cmdSeq, Fw::CmdResponse::VALIDATION_ERROR);
        return;
    }

    m_exposureMs = exposureMs;
    // Send command to hardware to set exposure
    // ...

    this->cmdResponse_out(opCode, cmdSeq, Fw::CmdResponse::OK);
}

bool StarTracker::parseStarTrackerData(
    const U8* buffer,
    F64& q0, F64& q1, F64& q2, F64& q3,
    U32& numStars
) {
    // Parse device-specific protocol
    // This is highly device-dependent
    // Example for demonstration:

    // Assume buffer format: [q0 (8 bytes)][q1 (8 bytes)][q2 (8 bytes)][q3 (8 bytes)][numStars (4 bytes)]
    memcpy(&q0, buffer, sizeof(F64));
    memcpy(&q1, buffer + 8, sizeof(F64));
    memcpy(&q2, buffer + 16, sizeof(F64));
    memcpy(&q3, buffer + 24, sizeof(F64));
    memcpy(&numStars, buffer + 32, sizeof(U32));

    // Validate quaternion normalization
    F64 norm = sqrt(q0*q0 + q1*q1 + q2*q2 + q3*q3);
    if (fabs(norm - 1.0) > 0.01) {
        return false; // Invalid quaternion
    }

    return true;
}

} // namespace Navigation
```

### Step 4: Integrate into Topology

Add the star tracker to your application topology:

```fpp
module MyApp {

    # Import the star tracker component
    instance starTracker: Navigation.StarTracker base id 0x0E00 \
        queue size Default.queueSize \
        stack size Default.stackSize \
        priority 100

    # Connect to rate group
    connections RateGroups {
        rateGroup10Hz.RateGroupMemberOut[5] -> starTracker.schedIn
    }

    # Connect standard ports
    connections FppStandardPorts {
        starTracker.cmdIn -> cmdDisp.seqCmdBuff[10]
        cmdDisp.compCmdSend -> starTracker.cmdIn

        starTracker.cmdRegOut -> cmdReg.componentRegistry
        starTracker.cmdResponseOut -> cmdDisp.compCmdStat

        starTracker.eventOut -> eventLogger.eventLogInput
        starTracker.textEventOut -> textLogger.TextLogger

        starTracker.tlmOut -> chanTlm.TlmRecv

        starTracker.timeGetOut -> timeComp.timeGetPort

        starTracker.prmGetOut -> prmDb.getPrm
        starTracker.prmSetOut -> prmDb.setPrm
    }

    # Connect to SPI driver
    connections StarTrackerConnections {
        starTracker.spiRead -> spiDriver.spiReadWrite[0]
        starTracker.spiWrite -> spiDriver.spiReadWrite[0]
    }

}
```

## Celestial Navigation Considerations

For missions implementing celestial navigation, consider these additional aspects:

### Star Catalog Management

- **Onboard catalog**: Store reduced star catalog appropriate for mission requirements
- **Magnitude limits**: Select stars based on sensor sensitivity and mission phase
- **Catalog updates**: Support ground-commanded catalog updates if needed
- **Memory optimization**: Use compressed catalog formats for resource-constrained systems

### Observation Processing

- **Image processing**: Centroiding, background subtraction, cosmic ray rejection
- **Star identification**: Pattern matching algorithms (e.g., pyramid algorithm, grid algorithm)
- **Lost-in-space recovery**: Initial attitude determination without a priori knowledge
- **Attitude propagation**: Between star tracker updates using IMU data

### Performance Requirements

- **Update rate**: Typically 1-10 Hz for star trackers
- **Accuracy**: Sub-arcsecond for high-precision missions
- **Reliability**: Fault detection and recovery mechanisms
- **Computational load**: Balance accuracy with available processing resources

### Operating Modes

1. **Acquisition mode**: Initial star pattern identification
2. **Tracking mode**: Normal operations with known attitude
3. **Lost-in-space mode**: Recovery after loss of attitude knowledge
4. **Safe mode**: Degraded operations for contingency situations

## Testing Navigation Components

### Unit Testing

- Test component logic independently from hardware
- Use mock sensor data
- Verify telemetry and event reporting
- Test command handling and parameter validation

### Integration Testing

- Test component interactions within topology
- Verify rate group scheduling
- Test data flow between components
- Validate end-to-end navigation pipeline

### Hardware-in-the-Loop Testing

- Interface with actual navigation sensors
- Validate hardware protocols
- Test performance with real sensor noise and dynamics
- Verify timing requirements

### Simulation Testing

- Use dynamics simulators to generate sensor inputs
- Test navigation algorithms with realistic scenarios
- Validate performance across operational envelope
- Test contingency and fault scenarios

## Performance Considerations

### Computational Resources

Navigation algorithms can be computationally intensive:

- **Kalman filtering**: Matrix operations scale with state size
- **Star identification**: Database searches and pattern matching
- **Orbit propagation**: Numerical integration of differential equations

**Optimization strategies:**
- Use fixed-point arithmetic where appropriate
- Leverage hardware acceleration (FPU, SIMD)
- Optimize algorithms for embedded systems
- Profile code to identify bottlenecks

### Memory Requirements

- **Star catalogs**: Can range from KB to MB depending on sky coverage
- **Filter state**: Covariance matrices for state estimation
- **Image buffers**: For star tracker image processing
- **Ephemeris data**: For celestial body positions

### Timing Constraints

- **Sensor reading**: Must meet hardware timing requirements
- **Filter updates**: Should complete within rate group period
- **Control updates**: Must meet stability requirements for control loops

## Resources and References

### F Prime Documentation

- [Component Development Guide](../framework/component-development.md)
- [Port Usage](../framework/ports.md)
- [Rate Groups](rate-group.md)
- [Driver-Manager Pattern](app-man-drv.md)

### Navigation Algorithm Resources

- **Star Trackers**:
  - Liebe, C.C. "Accuracy performance of star trackers - a tutorial"
  - Mortari, D. "Search-less algorithm for star pattern recognition"

- **Attitude Determination**:
  - Markley, F.L. and Crassidis, J.L. "Fundamentals of Spacecraft Attitude Determination and Control"
  - Wertz, J.R. "Spacecraft Attitude Determination and Control"

- **Kalman Filtering**:
  - Kalman, R.E. "A new approach to linear filtering and prediction problems"
  - Bar-Shalom, Y. "Estimation with Applications to Tracking and Navigation"

### External Libraries

Consider these open-source libraries for navigation algorithms:

- **Eigen**: C++ template library for linear algebra
- **SOFA**: IAU Standards of Fundamental Astronomy library for celestial mechanics
- **SPICE**: NASA's toolkit for space geometry calculations
- **KF/EKF implementations**: Various open-source Kalman filter libraries

## Community Contributions

The [fprime-community](https://github.com/fprime-community) organization hosts third-party contributions, including sensor drivers and specialized components. Check for:

- `fprime-sensors`: Sensor driver repository (alpha)
- Mission-specific repositories that may include navigation examples
- Community-contributed design patterns

When developing navigation components, consider contributing them back to the community to benefit other missions.

## Conclusion

While F Prime does not provide built-in navigation or celestial navigation components, its flexible architecture enables integration of custom navigation systems tailored to specific mission requirements. By following F Prime design patterns and leveraging the component framework, developers can create robust navigation solutions that integrate seamlessly with F Prime's commanding, telemetry, and operational infrastructure.

Key takeaways:

1. Design navigation components following F Prime patterns (driver-manager-application)
2. Use appropriate rate groups for different navigation update rates
3. Define custom port types for navigation data exchange
4. Integrate external navigation libraries through wrapper components
5. Implement comprehensive testing at unit, integration, and hardware levels
6. Consider computational, memory, and timing constraints
7. Leverage community resources and contribute back where appropriate

For mission-specific navigation requirements, work with navigation domain experts to ensure algorithms and implementations meet performance, accuracy, and reliability requirements.
