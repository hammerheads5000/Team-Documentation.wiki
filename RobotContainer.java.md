RobotContainer is the center of most of the robot's programming. It relates all the [[Commands]] and [[Subsystems]]. See [WPILib's Documentation on RobotContainer](https://docs.wpilib.org/en/stable/docs/software/commandbased/structuring-command-based-project.html#robotcontainer).
# Structure
The basic structure is as follows:
```java
/**
 * This class is where the bulk of the robot should be declared. Since Command-based is a
 * "declarative" paradigm, very little robot logic should actually be handled in the {@link Robot}
 * periodic methods (other than the scheduler calls). Instead, the structure of the robot (including
 * subsystems, commands, and trigger mappings) should be declared here.
 */
public class RobotContainer {
  // Define robot components
  private TalonSRX talon1 = new TalonSRX(OperatorConstants.talon3Port);
  private TalonSRX talon2 = new TalonSRX(OperatorConstants.talon4Port);
  private DoubleSolenoid solenoid = new DoubleSolenoid(PneumaticsModuleType.CTREPCM, 2, 3);
  private OtherComponent otherComponent = new OtherComponent(0);

  // Define subsystems
  private final ExampleSubsystem m_exampleSubsystem = new ExampleSubsystem(talon1);
  
  private MoveMotors talon1Command = new MoveMotors(talon1);
  private MoveMotors talon2Command = new MoveMotors(talon2);
  private ExampleCommand exampleCommand = new ExampleCommand(m_exampleSubsystem);
  
  // Define controllers
  private final CommandXboxController m_driverController =
      new CommandXboxController(OperatorConstants.kDriverControllerPort);
  
  // Define triggers
  private Trigger doSomething = m_driverController.leftBumper();
  private Trigger doSomethingElse = m_driverController.rightBumper();

  /** The container for the robot. Contains subsystems, OI devices, and commands. Called on creation. */
  public RobotContainer() {
    otherComponent.resetSomething();
    
    // Configure the trigger bindings
    configureBindings();
  }

  /**
   * Use this method to define your trigger->command mappings. Triggers can be created via the
   * {@link Trigger#Trigger(java.util.function.BooleanSupplier)} constructor with an arbitrary
   * predicate, or via the named factories in {@link
   * edu.wpi.first.wpilibj2.command.button.CommandGenericHID}'s subclasses for {@link
   * CommandXboxController Xbox}/{@link edu.wpi.first.wpilibj2.command.button.CommandPS4Controller
   * PS4} controllers or {@link edu.wpi.first.wpilibj2.command.button.CommandJoystick Flight
   * joysticks}.
   */
  private void configureBindings() {
    // Examples of setting triggers to inline commands
    doSomething.onTrue(new InstantCommand(() -> solenoid.set(Value.kForward)));
    doSomething.onFalse(new InstantCommand(() -> solenoid.set(Value.kReverse)));
    // Or to a pre-defined command
    doSomethingElse.whileTrue(talon2Command);
  }

  /**
   * Use this to pass the autonomous command to the main {@link Robot} class.
   *
   * @return the command to run in autonomous
   */
  public Command getAutonomousCommand() {
    // An example command will be run in autonomous
    return Autos.exampleAuto(m_exampleSubsystem);
  }
}
```
## Robot Components
```java
private TalonSRX talon1 = new TalonSRX(OperatorConstants.talon3Port);
private TalonSRX talon2 = new TalonSRX(OperatorConstants.talon4Port);
private DoubleSolenoid solenoid = new DoubleSolenoid(PneumaticsModuleType.CTREPCM, 2, 3);
private OtherComponent otherComponent = new OtherComponent(0);
```
This is where you define hardware components on the robot, such as motors, solenoids, etc.

Our now preferred approach is to define these in `Constants.java`, and then access them in RobotContainer, as it erases the need for magic numbers or long constant names in RobotContainer.
## Subsystems
```java
private final ExampleSubsystem m_exampleSubsystem = new ExampleSubsystem(talon1);
```
You create the robot's [[subsystems]] here, passing in previously defined components.
## Commands
```java
private MoveMotors talon1Command = new MoveMotors(talon1);
private MoveMotors talon2Command = new MoveMotors(talon2);
private ExampleCommand exampleCommand = new ExampleCommand(m_exampleSubsystem);
```
This is where you define [[commands]] that can be mapped to buttons to perform actions. They usually take [[subsystems]] and components as arguments. Keep in mind that these cannot be directly used in autos because it can cause issues with the command scheduler. Instead, use PathPlanner's [wrappedEventCommand](https://pathplanner.dev/api/java/com/pathplanner/lib/auto/CommandUtil.html#wrappedEventCommand(edu.wpi.first.wpilibj2.command.Command)).
## Controllers
```java
private final CommandXboxController m_driverController =
      new CommandXboxController(OperatorConstants.kDriverControllerPort);
```
We use the `CommandXboxController` because of its ease in binding buttons to [[commands]]. In code from previous years, you might see the `Joystick` class. 
## Triggers
```java
private Trigger doSomething = m_driverController.leftBumper();
private Trigger doSomethingElse = m_driverController.rightBumper();
```
These represent when a button is pressed. They can be bound to [[commands]], so that a command is executed when a button is pressed. They are named after what action is to be executed, not the button, because then the button can be changed while still executing the same action.
## configureBindings
```java
private void configureBindings() {
  // Examples of setting triggers to inline commands
  doSomething.onTrue(new InstantCommand(() -> solenoid.set(Value.kForward)));
  doSomething.onFalse(new InstantCommand(() -> solenoid.set(Value.kReverse)));
  // Or to a pre-defined command
  doSomethingElse.whileTrue(talon2Command);
}
```
This is where said triggers are bound to [[commands]] so that they execute an action. Here is a common place to use [inline commands](https://github.com/hammerheads5000/Team-Documentation/wiki/Commands#inline-commands).