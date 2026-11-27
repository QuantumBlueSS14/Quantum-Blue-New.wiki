# Upstream's Coding Guidelines
Our guidelines are WIP but are still based off of WizDen's and Impstation's, so feel free to check those as well:

Wizden's:
https://docs.spacestation14.com/en/general-development/codebase-info/conventions.html

Impstation's:
https://github.com/impstation/imp-station-14/wiki/Coding-Standards

# General notes
- Ensure that your changelog is formatted as provided in the PR template. Only player-facing changes need a changelog. Ask for help if you need it!
- Map changelogs should specify the map they're for and be thorough!! For example:
> - tweak: Asterisk: Gave the HoP a funding allocation computer
> - tweak: Atlas: Added two chem shelves to medbay
> - tweak: Byoin: Fixed up solars
> - tweak: Chibi: Completely redone arrivals
> - tweak: Dash: The station is a whole lot dirtier now. Janitors get to work!
> - tweak: Elkridge: Fixed some floor inconsistencies
> - tweak: Pebble: Central area had some tidying up
- If you're porting something from an existing author, make sure they're included as a co-author. The easiest way to do this is by cherry-picking.
- Also if porting, make sure you're [cherrypicking](https://www.atlassian.com/git/tutorials/cherry-pick)! Copy-pasted ports will not be accepted. Ask for help if you need it!
- **Make sure to test your PR in game!!!**


# Code comments
Any additions you make to a non-Quantum Blue file should include comments in the code denoting it as a QB change. Doing so prevents these changes from being lost in upstream merge conflicts. The two ways it can be done depend on how much is changed;

If it's a single line change:

`  - type: Speech
    speechSounds: Monkey
    speechVerb: Monkey
    allowedEmotes: ['Scream', 'Laugh'] # QB Edit`

If it's a multiple line change:

`# QB Edit Start`
  `- type: Speech
    speechSounds: Monkey
    speechVerb: Monkey
    allowedEmotes: ['Scream', 'Laugh']`
  `# QB Edit End`

If you are changing a value, where it might be worth noting the original:

`- type: entity
  parent: BaseMachineCircuitboard
  id: DawInstrumentMachineCircuitboard
  name: digital audio workstation machine board
  components:
  - type: Sprite
    state: service
  - type: MachineBoard
    prototype: DawInstrument
    stackRequirements:
      Glass: 1
      Cable: 5 # QB Edit - was 1
      Capacitor: 2 # QB Edit - `

# YAML
- Avoid obsolete components where possible.
- Make use of parenting and component inheritance for complex entities where possible.
- Avoid making duplicate prototypes as much as possible. If making changes to a prototype that already exists then you should edit the original YAML instead of cloning it. Some exceptions may be granted.
- All entity names must be lowercase for consistency. There may be exceptions where being uppercase is the point.

# CS
- Organise your usings alphabetically. Any upstream usings should be at the top, and our ported usings should be commented underneath. Same goes for dependencies.
- Use // QB to comment on any non-Impstation file where you make edits. This includes changes to files we port from other downstreams.
- Similarly, if you're porting from somewhere else, leave a comment indicating where that section of code is from.
- If something CAN go in an _QB directory, it SHOULD go in an _QB directory, for ease of upkeep.

Code MUST come with comments where applicable, this applies most heavily to:
- Datafield Variables
- Classes
- Functions
Each of these should come with summary comments giving a brief explanation of what the applicable codes purpose is and what it does. This is highly important as it allows people needing to work on your code in the future to understand exactly what is going on. It can also help those who largely work with just YAML.

It is important to remember that people working on this project are of totally varying skill levels. Do not assume that because code is readable to YOU that it will be readable to EVERYONE. Always comment your code where possible.

An example of a well documented Component from IconSmoothComponent.cs
`/// <summary>
///     Makes sprites of other grid-aligned entities like us connect.
/// </summary>
/// <remarks>
///     The system is based on Baystation12's smoothwalling, and thus will work with those.
///     To use, set <c>base</c> equal to the prefix of the corner states in the sprite base RSI.
///     Any objects with the same <c>key</c> will connect.
/// </remarks>
[RegisterComponent]
public sealed partial class IconSmoothComponent : Component
{
    [ViewVariables(VVAccess.ReadWrite), DataField("enabled")]
    public bool Enabled = true;

    public (EntityUid?, Vector2i)? LastPosition;

    /// <summary>
    ///     We will smooth with other objects with the same key.
    /// </summary>
    [ViewVariables(VVAccess.ReadWrite), DataField("key")]
    public string? SmoothKey { get; private set; }

    /// <summary>
    ///     Additional keys to smooth with.
    /// </summary>
    [DataField]
    public List<string> AdditionalKeys = new();

    /// <summary>
    ///     Prepended to the RSI state.
    /// </summary>
    [ViewVariables(VVAccess.ReadWrite), DataField("base")]
    public string StateBase { get; set; } = string.Empty;

    [DataField("shader", customTypeSerializer:typeof(PrototypeIdSerializer<ShaderPrototype>))]
    public string? Shader;

    /// <summary>
    ///     Mode that controls how the icon should be selected.
    /// </summary>
    [ViewVariables(VVAccess.ReadWrite), DataField("mode")]
    public IconSmoothingMode Mode = IconSmoothingMode.Corners;

    /// <summary>
    ///     Used by <see cref="IconSmoothSystem"/> to reduce redundant updates.
    /// </summary>
    internal int UpdateGeneration { get; set; }
}`

An example of a well documented function from AnimalHusbandrySystemImp.cs
`    /// <summary>
    /// Handles growing an infant by deleting the current mob and making a new one
    /// This also transfers the previous components to the new mob
    /// </summary>
    /// <param name="_infant">The infant that will be aging</param>
    /// <returns>Whether the infant was successfully grown or not. If this returns false then likely there is something wrong</returns>
    private bool AdvanceStage(Entity<ImpInfantComponent> infant)
    {
        bool isAdult = false;

        var newStage = SpawnNewMob(infant, infant.Comp.NextStage);

        if (newStage == null)
            return false;

        if (!_prototype.Resolve(infant.Comp.OffspringSettings, out var settings))
            return false;

        // If someone is in this thing, move them over as well
        if (_mind.TryGetMind(infant, out var mind, out var mindComp))
            _mind.TransferTo(mind, newStage);

        isAdult = !_entManager.TryGetComponent<InfantComponent>(newStage, out var comp);

        // Make sure the relevant Data like damage carries over
        _cloning.CloneComponents(infant, (EntityUid)newStage, settings);

        // If there is a ghost role attached to this mob, keep it
        if (_entManager.TryGetComponent<GhostRoleComponent>(infant, out var ghostComp))
        {
            AddComp<GhostRoleComponent>((EntityUid)newStage);
            CopyComp(infant, (EntityUid)newStage, ghostComp);
        }

        QueueDel(infant);

        // So they don't immediately try to breed the second they grow up
        if(isAdult && _entManager.TryGetComponent<ImpReproductiveComponent>(newStage, out var reproComp))
            reproComp.NextSearch = _time.CurTime + _random.Next(reproComp.MinSearchAttemptInterval, reproComp.MaxSearchAttemptInterval);

        return isAdult;
    }`

Small Catches:
- No Magic Numbers (All Numbers must be done through a variable)
- Use Entity<Component> when passing around Components in functions
- Any player facing text should use localization
- Use LocId instead of string for localization so they are validated

Guard Clauses:
- Guard Clauses are the act of avoiding wrapping code within an if statement and instead using an if statement to cut off code where possible.

This example is with a guard clause, the if statement exist as two lines that run before the code does and call a return if the condition is met, resulting in the proceeding code not running:
`if (!condition)
  return;

var foo = ent.Comp;
DoSomeStuff(foo.Bar);
// ... etc`

This is an example without a guard clause, involving wrapping the code within the if statement. while largely this can function the same, stopping the inner code running, when these if statements start to get nested within each other it risks it becoming unreadable and more difficult to work with.
`if (condition)
{
  var foo = ent.Comp;
  DoSomeStuff(foo.Bar);
  // ... etc
}`

# TODOs

TODO can be tempting things to put in your code as they're very good on keeping notes on things that need to be done.

HOWEVER

Avoid placing in TODOs and leaving them there wherever possible. While these are good for letting people know what needs to be worked on as well as the issues with code it also leads to the insurmountable tech debt that SS14 is currently build upon. Glancing within Robust and certain other core files of the game it's very easy to find plenty of TODOs that amount to just "Redo this entire thing."

If you find yourself in a position where you NEED to leave a TODO in a project due to issues you are having, _ASK ABOUT IT BEFOREHAND_. It is better to squash a TODO _BEFORE_ it can be merged into the codebase rather than some unknown time after. The same applies to adding in code with the express purpose of reworking it in a future project. Any code you are attempting to PR should be code that you are satisfied with calling "Finished" and should not be code you are hoping someone else will fix one day.


***

For questions, assistance, debugging etc. feel free to ping any of the development help roles in [our Discord](https://discord.gg/jesCmMtq64).