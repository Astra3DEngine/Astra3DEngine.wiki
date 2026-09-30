# Chapter 4: Scripting System Design

## Overview

This document describes in detail the scripting system design for Astra 3D Engine. It uses a layered architecture so that users of different skill levels can get started easily.

---

## 4.1 Layered Architecture Design

```mermaid
graph TD
    L1["Level 1: Preset Components (zero-code drag &amp; drop)"]
    L2["Level 2: Block Programming (visual, simple)"]
    L3["Level 3: Simplified Scripts (GDScript-like)"]
    L4["Level 4: JavaScript (full, professional)"]

    L1 --> L2
    L2 --> L3
    L3 --> L4
```

---

## 4.2 Level 1: Preset Component System

### 2.1 Component Base Structure

```javascript
// Component base class
class Component {
  constructor(gameObject, config = {}) {
    this.gameObject = gameObject;
    this.enabled = true;
    this.uuid = generateUUID();

    // Initialize properties from config
    Object.assign(this, this.getDefaultConfig(), config);
  }

  // Implemented by subclasses
  getDefaultConfig() {
    return {};
  }
  start() {} // Called when the component starts
  update(deltaTime) {} // Called every frame
  onDestroy() {} // Called on destruction
}
```

### 2.2 Preset Component List

#### Movement Components

```javascript
// Linear movement component
class MoveForward extends Component {
  static displayName = 'Move Forward';
  static icon = '➡️';
  static category = 'Movement';

  getDefaultConfig() {
    return {
      speed: 5, // Movement speed
      direction: [0, 0, 1], // Movement direction
      localSpace: true, // Whether to use local coordinates
    };
  }

  static properties = [
    { name: 'speed', type: 'number', label: 'Speed', min: 0, max: 100, step: 0.1 },
    { name: 'direction', type: 'vector3', label: 'Direction' },
    { name: 'localSpace', type: 'boolean', label: 'Local Space' },
  ];

  update(deltaTime) {
    const moveVector = new THREE.Vector3(...this.direction)
      .normalize()
      .multiplyScalar(this.speed * deltaTime);

    if (this.localSpace) {
      moveVector.applyQuaternion(this.gameObject.quaternion);
    }

    this.gameObject.position.add(moveVector);
  }
}

// Keyboard movement component
class KeyboardMovement extends Component {
  static displayName = 'Keyboard Movement';
  static icon = '🎮';
  static category = 'Movement';

  getDefaultConfig() {
    return {
      forwardKey: 'W',
      backwardKey: 'S',
      leftKey: 'A',
      rightKey: 'D',
      speed: 5,
      sprintKey: 'Shift',
      sprintMultiplier: 2,
    };
  }

  static properties = [
    { name: 'forwardKey', type: 'key', label: 'Forward Key' },
    { name: 'backwardKey', type: 'key', label: 'Backward Key' },
    { name: 'leftKey', type: 'key', label: 'Left Key' },
    { name: 'rightKey', type: 'key', label: 'Right Key' },
    { name: 'speed', type: 'number', label: 'Speed', min: 0, max: 50 },
    { name: 'sprintKey', type: 'key', label: 'Sprint Key' },
    { name: 'sprintMultiplier', type: 'number', label: 'Sprint Multiplier', min: 1, max: 5 },
  ];

  update(deltaTime) {
    const input = this.gameObject.engine.input;
    let speed = this.speed;

    if (input.isKeyDown(this.sprintKey)) {
      speed *= this.sprintMultiplier;
    }

    const velocity = new THREE.Vector3();

    if (input.isKeyDown(this.forwardKey)) velocity.z -= 1;
    if (input.isKeyDown(this.backwardKey)) velocity.z += 1;
    if (input.isKeyDown(this.leftKey)) velocity.x -= 1;
    if (input.isKeyDown(this.rightKey)) velocity.x += 1;

    if (velocity.length() > 0) {
      velocity.normalize().multiplyScalar(speed * deltaTime);
      this.gameObject.position.add(velocity);
    }
  }
}

// Follow target component
class FollowTarget extends Component {
  static displayName = 'Follow Target';
  static icon = '🎯';
  static category = 'Movement';

  getDefaultConfig() {
    return {
      target: null, // Target object reference
      offset: [0, 0, 0], // Offset
      smoothSpeed: 5, // Smoothing speed
      followX: true,
      followY: true,
      followZ: true,
    };
  }

  static properties = [
    { name: 'target', type: 'gameObject', label: 'Target Object' },
    { name: 'offset', type: 'vector3', label: 'Offset' },
    { name: 'smoothSpeed', type: 'number', label: 'Smooth Speed', min: 0, max: 20 },
    { name: 'followX', type: 'boolean', label: 'Follow X Axis' },
    { name: 'followY', type: 'boolean', label: 'Follow Y Axis' },
    { name: 'followZ', type: 'boolean', label: 'Follow Z Axis' },
  ];

  update(deltaTime) {
    if (!this.target) return;

    const targetPos = this.target.position.clone().add(new THREE.Vector3(...this.offset));
    const currentPos = this.gameObject.position;

    const lerpFactor = 1 - Math.exp(-this.smoothSpeed * deltaTime);

    if (this.followX) currentPos.x = THREE.MathUtils.lerp(currentPos.x, targetPos.x, lerpFactor);
    if (this.followY) currentPos.y = THREE.MathUtils.lerp(currentPos.y, targetPos.y, lerpFactor);
    if (this.followZ) currentPos.z = THREE.MathUtils.lerp(currentPos.z, targetPos.z, lerpFactor);
  }
}
```

#### Rotation Components

```javascript
// Continuous rotation component
class RotateContinuous extends Component {
  static displayName = 'Continuous Rotation';
  static icon = '🔄';
  static category = 'Rotation';

  getDefaultConfig() {
    return {
      rotationSpeed: [0, 45, 0], // Rotation per second in degrees (x, y, z)
      localSpace: true,
    };
  }

  static properties = [
    { name: 'rotationSpeed', type: 'vector3', label: 'Rotation Speed (deg/s)' },
    { name: 'localSpace', type: 'boolean', label: 'Local Space' },
  ];

  update(deltaTime) {
    const rotation = new THREE.Euler(
      THREE.MathUtils.degToRad(this.rotationSpeed[0] * deltaTime),
      THREE.MathUtils.degToRad(this.rotationSpeed[1] * deltaTime),
      THREE.MathUtils.degToRad(this.rotationSpeed[2] * deltaTime)
    );

    if (this.localSpace) {
      this.gameObject.rotation.x += rotation.x;
      this.gameObject.rotation.y += rotation.y;
      this.gameObject.rotation.z += rotation.z;
    } else {
      // World space rotation
      const quaternion = new THREE.Quaternion().setFromEuler(rotation);
      this.gameObject.quaternion.premultiply(quaternion);
    }
  }
}

// Look at target component
class LookAtTarget extends Component {
  static displayName = 'Look At Target';
  static icon = '👁️';
  static category = 'Rotation';

  getDefaultConfig() {
    return {
      target: null,
      smoothSpeed: 5,
      lockX: false,
      lockY: false,
      lockZ: false,
    };
  }

  static properties = [
    { name: 'target', type: 'gameObject', label: 'Target Object' },
    { name: 'smoothSpeed', type: 'number', label: 'Smooth Speed', min: 0, max: 20 },
    { name: 'lockX', type: 'boolean', label: 'Lock X Axis' },
    { name: 'lockY', type: 'boolean', label: 'Lock Y Axis' },
    { name: 'lockZ', type: 'boolean', label: 'Lock Z Axis' },
  ];

  update(deltaTime) {
    if (!this.target) return;

    const direction = new THREE.Vector3().subVectors(
      this.target.position,
      this.gameObject.position
    );

    if (direction.length() < 0.001) return;

    const targetQuaternion = new THREE.Quaternion().setFromUnitVectors(
      new THREE.Vector3(0, 0, 1),
      direction.normalize()
    );

    this.gameObject.quaternion.slerp(targetQuaternion, 1 - Math.exp(-this.smoothSpeed * deltaTime));
  }
}
```

#### Physics Components

```javascript
// Simple gravity component
class SimpleGravity extends Component {
  static displayName = 'Simple Gravity';
  static icon = '⬇️';
  static category = 'Physics';

  getDefaultConfig() {
    return {
      gravity: -9.8,
      groundLevel: 0,
      bounceFactor: 0.5,
    };
  }

  static properties = [
    { name: 'gravity', type: 'number', label: 'Gravity Acceleration', min: -50, max: 0 },
    { name: 'groundLevel', type: 'number', label: 'Ground Level' },
    { name: 'bounceFactor', type: 'number', label: 'Bounce Factor', min: 0, max: 1 },
  ];

  start() {
    this.velocity = 0;
  }

  update(deltaTime) {
    this.velocity += this.gravity * deltaTime;
    this.gameObject.position.y += this.velocity * deltaTime;

    // Ground collision detection
    if (this.gameObject.position.y <= this.groundLevel) {
      this.gameObject.position.y = this.groundLevel;
      this.velocity = -this.velocity * this.bounceFactor;

      if (Math.abs(this.velocity) < 0.1) {
        this.velocity = 0;
      }
    }
  }
}

// Jump component
class JumpOnKey extends Component {
  static displayName = 'Jump On Key';
  static icon = '🦘';
  static category = 'Physics';

  getDefaultConfig() {
    return {
      jumpKey: 'Space',
      jumpForce: 10,
      groundLevel: 0,
      doubleJump: false,
    };
  }

  static properties = [
    { name: 'jumpKey', type: 'key', label: 'Jump Key' },
    { name: 'jumpForce', type: 'number', label: 'Jump Force', min: 0, max: 30 },
    { name: 'groundLevel', type: 'number', label: 'Ground Level' },
    { name: 'doubleJump', type: 'boolean', label: 'Allow Double Jump' },
  ];

  start() {
    this.velocity = 0;
    this.jumpCount = 0;
    this.maxJumps = this.doubleJump ? 2 : 1;
  }

  update(deltaTime) {
    const input = this.gameObject.engine.input;

    // Detect jump input
    if (input.isKeyJustPressed(this.jumpKey) && this.jumpCount < this.maxJumps) {
      this.velocity = this.jumpForce;
      this.jumpCount++;
    }

    // Apply gravity
    this.velocity -= 20 * deltaTime;
    this.gameObject.position.y += this.velocity * deltaTime;

    // Ground detection
    if (this.gameObject.position.y <= this.groundLevel) {
      this.gameObject.position.y = this.groundLevel;
      this.velocity = 0;
      this.jumpCount = 0;
    }
  }
}
```

#### Trigger Components

```javascript
// Area trigger
class TriggerZone extends Component {
  static displayName = 'Trigger Zone';
  static icon = '⚡';
  static category = 'Trigger';

  getDefaultConfig() {
    return {
      size: [2, 2, 2],
      onEnter: null, // Event: on enter
      onExit: null, // Event: on exit
      targetTag: '', // Detect objects with a specific tag
    };
  }

  static properties = [
    { name: 'size', type: 'vector3', label: 'Zone Size' },
    { name: 'onEnter', type: 'event', label: 'Enter Event' },
    { name: 'onExit', type: 'event', label: 'Exit Event' },
    { name: 'targetTag', type: 'string', label: 'Target Tag' },
  ];

  start() {
    this.objectsInside = new Set();
  }

  update(deltaTime) {
    const allObjects = this.gameObject.engine.sceneManager.getAllGameObjects();

    for (const obj of allObjects) {
      if (obj === this.gameObject) continue;
      if (this.targetTag && !obj.tags.includes(this.targetTag)) continue;

      const isInside = this.checkInside(obj);
      const wasInside = this.objectsInside.has(obj.id);

      if (isInside && !wasInside) {
        this.objectsInside.add(obj.id);
        this.triggerEvent('onEnter', obj);
      } else if (!isInside && wasInside) {
        this.objectsInside.delete(obj.id);
        this.triggerEvent('onExit', obj);
      }
    }
  }

  checkInside(other) {
    const halfSize = new THREE.Vector3(...this.size).multiplyScalar(0.5);
    const pos = this.gameObject.position;
    const otherPos = other.position;

    return (
      Math.abs(otherPos.x - pos.x) <= halfSize.x &&
      Math.abs(otherPos.y - pos.y) <= halfSize.y &&
      Math.abs(otherPos.z - pos.z) <= halfSize.z
    );
  }

  triggerEvent(eventName, otherObject) {
    const event = this[eventName];
    if (event && typeof event === 'function') {
      event(otherObject);
    }
  }
}
```

#### Animation Components

```javascript
// Simple animation playback
class PlayAnimation extends Component {
  static displayName = 'Play Animation';
  static icon = '🎬';
  static category = 'Animation';

  getDefaultConfig() {
    return {
      animationName: '',
      loop: true,
      speed: 1,
      autoPlay: true,
    };
  }

  static properties = [
    { name: 'animationName', type: 'animation', label: 'Animation' },
    { name: 'loop', type: 'boolean', label: 'Loop' },
    { name: 'speed', type: 'number', label: 'Speed', min: 0.1, max: 5 },
    { name: 'autoPlay', type: 'boolean', label: 'Auto Play' },
  ];

  start() {
    if (this.autoPlay) {
      this.play();
    }
  }

  play() {
    const mixer = this.gameObject.animationMixer;
    if (mixer && this.animationName) {
      const action = mixer.clipAction(this.animationName);
      action.setLoop(this.loop ? THREE.LoopRepeat : THREE.LoopOnce);
      action.timeScale = this.speed;
      action.play();
    }
  }
}

// Color pulse
class ColorPulse extends Component {
  static displayName = 'Color Pulse';
  static icon = '🌈';
  static category = 'Animation';

  getDefaultConfig() {
    return {
      color1: '#ff0000',
      color2: '#0000ff',
      speed: 1,
    };
  }

  static properties = [
    { name: 'color1', type: 'color', label: 'Color 1' },
    { name: 'color2', type: 'color', label: 'Color 2' },
    { name: 'speed', type: 'number', label: 'Speed', min: 0.1, max: 10 },
  ];

  update(deltaTime) {
    const time = this.gameObject.engine.time * this.speed;
    const t = (Math.sin(time) + 1) / 2;

    const color1 = new THREE.Color(this.color1);
    const color2 = new THREE.Color(this.color2);

    const material = this.gameObject.getComponent('MeshRenderer')?.material;
    if (material) {
      material.color.lerpColors(color1, color2, t);
    }
  }
}
```

### 2.3 Component Registration System

```javascript
// Component registry
const ComponentRegistry = {
  components: new Map(),
  categories: new Map(),

  register(componentClass) {
    const name = componentClass.name;
    this.components.set(name, componentClass);

    // Organize by category
    const category = componentClass.category || 'Other';
    if (!this.categories.has(category)) {
      this.categories.set(category, []);
    }
    this.categories.get(category).push(componentClass);
  },

  get(name) {
    return this.components.get(name);
  },

  getByCategory(category) {
    return this.categories.get(category) || [];
  },

  getAllCategories() {
    return Array.from(this.categories.keys());
  },
};

// Register all preset components
ComponentRegistry.register(MoveForward);
ComponentRegistry.register(KeyboardMovement);
ComponentRegistry.register(FollowTarget);
ComponentRegistry.register(RotateContinuous);
ComponentRegistry.register(LookAtTarget);
ComponentRegistry.register(SimpleGravity);
ComponentRegistry.register(JumpOnKey);
ComponentRegistry.register(TriggerZone);
ComponentRegistry.register(PlayAnimation);
ComponentRegistry.register(ColorPulse);
```
---

## 4.3 Level 2: Block Programming System

### 3.1 Block Types

```javascript
// Block base class
class Block {
  constructor(config = {}) {
    this.id = generateUUID();
    this.type = this.constructor.type;
    this.next = null; // Next block
    this.inputs = {}; // Input connections
    this.config = config; // Configuration parameters
  }

  // Execute the block logic
  execute(context) {
    throw new Error('Subclasses must implement the execute method');
  }
}

// Event block (trigger)
class EventBlock extends Block {
  static type = 'event';
  static category = 'Event';
}

// Condition block
class ConditionBlock extends Block {
  static type = 'condition';
  static category = 'Condition';
}

// Action block
class ActionBlock extends Block {
  static type = 'action';
  static category = 'Action';
}

// Value block
class ValueBlock extends Block {
  static type = 'value';
  static category = 'Value';
}
```

### 3.2 Preset Blocks

```javascript
// Event: game start
class OnGameStart extends EventBlock {
  static displayName = 'When the game starts';
  static icon = '▶️';

  execute(context) {
    // Trigger the next block in the chain
    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Event: key pressed
class OnKeyPress extends EventBlock {
  static displayName = 'When a key is pressed';
  static icon = '⌨️';

  constructor(config) {
    super(config);
    this.key = config.key || 'Space';
  }

  static properties = [{ name: 'key', type: 'key', label: 'Key' }];

  execute(context) {
    const input = context.engine.input;
    if (input.isKeyJustPressed(this.key)) {
      if (this.next) {
        this.next.execute(context);
      }
    }
  }
}

// Event: collision occurs
class OnCollision extends EventBlock {
  static displayName = 'When a collision occurs';
  static icon = '💥';

  constructor(config) {
    super(config);
    this.targetTag = config.targetTag || '';
  }

  static properties = [{ name: 'targetTag', type: 'string', label: 'Target Tag' }];

  execute(context) {
    // Triggered by the physics system
  }
}

// Condition: if
class IfCondition extends ConditionBlock {
  static displayName = 'If';
  static icon = '❓';

  constructor(config) {
    super(config);
    this.condition = config.condition; // Connected to a value block
    this.trueBranch = null; // The true branch
    this.falseBranch = null; // The false branch
  }

  execute(context) {
    const result = this.condition ? this.condition.execute(context) : false;

    if (result && this.trueBranch) {
      this.trueBranch.execute(context);
    } else if (!result && this.falseBranch) {
      this.falseBranch.execute(context);
    }

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: move object
class MoveObject extends ActionBlock {
  static displayName = 'Move Object';
  static icon = '➡️';

  constructor(config) {
    super(config);
    this.target = config.target;
    this.direction = config.direction;
    this.distance = config.distance;
  }

  static properties = [
    { name: 'target', type: 'gameObject', label: 'Target Object' },
    { name: 'direction', type: 'vector3', label: 'Direction' },
    { name: 'distance', type: 'number', label: 'Distance' },
  ];

  execute(context) {
    const target = this.target || context.gameObject;
    const direction = new THREE.Vector3(...this.direction).normalize();
    target.position.add(direction.multiplyScalar(this.distance));

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: set position
class SetPosition extends ActionBlock {
  static displayName = 'Set Position';
  static icon = '📍';

  constructor(config) {
    super(config);
    this.target = config.target;
    this.position = config.position;
  }

  static properties = [
    { name: 'target', type: 'gameObject', label: 'Target Object' },
    { name: 'position', type: 'vector3', label: 'Position' },
  ];

  execute(context) {
    const target = this.target || context.gameObject;
    target.position.set(...this.position);

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: play sound
class PlaySound extends ActionBlock {
  static displayName = 'Play Sound';
  static icon = '🔊';

  constructor(config) {
    super(config);
    this.sound = config.sound;
    this.volume = config.volume || 1;
  }

  static properties = [
    { name: 'sound', type: 'audio', label: 'Sound' },
    { name: 'volume', type: 'number', label: 'Volume', min: 0, max: 1 },
  ];

  execute(context) {
    context.engine.audio.play(this.sound, this.volume);

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: destroy object
class DestroyObject extends ActionBlock {
  static displayName = 'Destroy Object';
  static icon = '🗑️';

  constructor(config) {
    super(config);
    this.target = config.target;
  }

  static properties = [{ name: 'target', type: 'gameObject', label: 'Target Object' }];

  execute(context) {
    const target = this.target || context.gameObject;
    context.engine.sceneManager.destroy(target);

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Action: spawn object
class SpawnObject extends ActionBlock {
  static displayName = 'Spawn Object';
  static icon = '✨';

  constructor(config) {
    super(config);
    this.prefab = config.prefab;
    this.position = config.position;
  }

  static properties = [
    { name: 'prefab', type: 'prefab', label: 'Prefab' },
    { name: 'position', type: 'vector3', label: 'Position' },
  ];

  execute(context) {
    const instance = context.engine.sceneManager.instantiate(this.prefab);
    instance.position.set(...this.position);

    if (this.next) {
      this.next.execute(context);
    }
  }
}

// Value: get position
class GetPosition extends ValueBlock {
  static displayName = 'Get Position';
  static icon = '📍';

  constructor(config) {
    super(config);
    this.target = config.target;
  }

  static properties = [{ name: 'target', type: 'gameObject', label: 'Target Object' }];

  execute(context) {
    const target = this.target || context.gameObject;
    return [target.position.x, target.position.y, target.position.z];
  }
}

// Value: math operation
class MathOperation extends ValueBlock {
  static displayName = 'Math Operation';
  static icon = '🔢';

  constructor(config) {
    super(config);
    this.operation = config.operation; // "add", "subtract", "multiply", "divide"
    this.value1 = config.value1;
    this.value2 = config.value2;
  }

  static properties = [
    { name: 'operation', type: 'select', label: 'Operation', options: ['Add', 'Subtract', 'Multiply', 'Divide'] },
    { name: 'value1', type: 'number', label: 'Value 1' },
    { name: 'value2', type: 'number', label: 'Value 2' },
  ];

  execute(context) {
    const v1 = typeof this.value1 === 'object' ? this.value1.execute(context) : this.value1;
    const v2 = typeof this.value2 === 'object' ? this.value2.execute(context) : this.value2;

    switch (this.operation) {
      case 'add':
        return v1 + v2;
      case 'subtract':
        return v1 - v2;
      case 'multiply':
        return v1 * v2;
      case 'divide':
        return v2 !== 0 ? v1 / v2 : 0;
    }
  }
}
```

### 3.3 Block Programming Visual Data Structure

```javascript
// Block program structure
const blockProgram = {
  id: 'program-1',
  name: 'Player Control',
  gameObjectId: 'player-uuid',
  blocks: [
    {
      id: 'block-1',
      type: 'OnKeyPress',
      config: { key: 'W' },
      next: 'block-2',
    },
    {
      id: 'block-2',
      type: 'MoveObject',
      config: {
        target: null, // null means the current object
        direction: [0, 0, -1],
        distance: 0.5,
      },
      next: null,
    },
    {
      id: 'block-3',
      type: 'OnKeyPress',
      config: { key: 'Space' },
      next: 'block-4',
    },
    {
      id: 'block-4',
      type: 'PlaySound',
      config: {
        sound: 'jump.mp3',
        volume: 0.8,
      },
      next: 'block-5',
    },
    {
      id: 'block-5',
      type: 'MoveObject',
      config: {
        target: null,
        direction: [0, 1, 0],
        distance: 2,
      },
      next: null,
    },
  ],
};
```
---

## 4.4 Level 3: Simplified Script System

### 4.1 Script Syntax Design

```javascript
// Simplified script syntax example
const scriptExample = `
// Player controller script
extends GameObject

// Property definitions (editable in the Inspector)
property speed = 5
property jumpForce = 10
property groundTag = "Ground"

// Internal variables
var velocity = Vector3(0, 0, 0)
var isGrounded = false

// Lifecycle functions
func start():
    print("Player initialized")
    position = Vector3(0, 5, 0)

func update(delta):
    # Movement controls
    if Input.is_key_pressed("W"):
        move_forward(speed * delta)
    if Input.is_key_pressed("S"):
        move_backward(speed * delta)
    if Input.is_key_pressed("A"):
        move_left(speed * delta)
    if Input.is_key_pressed("D"):
        move_right(speed * delta)
    
    # Jump
    if Input.is_key_just_pressed("Space") and isGrounded:
        velocity.y = jumpForce
        isGrounded = false
    
    # Apply gravity
    velocity.y -= 20 * delta
    position += velocity * delta
    
    # Ground detection
    if position.y <= 0:
        position.y = 0
        velocity.y = 0
        isGrounded = true

func on_collision_enter(other):
    if other.has_tag("Coin"):
        other.destroy()
        print("Coin collected!")
`;
```

### 4.2 Script Parser

```javascript
class ScriptParser {
  constructor() {
    this.keywords = [
      'extends',
      'property',
      'var',
      'func',
      'if',
      'else',
      'for',
      'while',
      'return',
      'and',
      'or',
      'not',
    ];
  }

  parse(source) {
    const lines = source
      .split('\n')
      .map((l) => l.trim())
      .filter((l) => l && !l.startsWith('#'));
    const ast = {
      extends: null,
      properties: [],
      variables: [],
      functions: [],
    };

    let currentFunction = null;

    for (const line of lines) {
      // Parse "extends"
      if (line.startsWith('extends ')) {
        ast.extends = line.substring(8).trim();
      }
      // Parse "property"
      else if (line.startsWith('property ')) {
        const match = line.match(/property\s+(\w+)\s*=\s*(.+)/);
        if (match) {
          ast.properties.push({
            name: match[1],
            value: this.parseValue(match[2]),
          });
        }
      }
      // Parse "var"
      else if (line.startsWith('var ')) {
        const match = line.match(/var\s+(\w+)\s*=\s*(.+)/);
        if (match) {
          ast.variables.push({
            name: match[1],
            value: this.parseValue(match[2]),
          });
        }
      }
      // Parse "func"
      else if (line.startsWith('func ')) {
        const match = line.match(/func\s+(\w+)\s*\(([^)]*)\)\s*:?/);
        if (match) {
          currentFunction = {
            name: match[1],
            params: match[2]
              .split(',')
              .map((p) => p.trim())
              .filter((p) => p),
            body: [],
          };
          ast.functions.push(currentFunction);
        }
      }
      // Parse the function body
      else if (currentFunction) {
        currentFunction.body.push(this.parseStatement(line));
      }
    }

    return ast;
  }

  parseValue(valueStr) {
    valueStr = valueStr.trim();

    // Number
    if (/^-?\d+(\.\d+)?$/.test(valueStr)) {
      return parseFloat(valueStr);
    }
    // String
    if (valueStr.startsWith('"') && valueStr.endsWith('"')) {
      return valueStr.slice(1, -1);
    }
    // Vector3
    if (valueStr.startsWith('Vector3(')) {
      const match = valueStr.match(/Vector3\(([^)]+)\)/);
      if (match) {
        const values = match[1].split(',').map((v) => parseFloat(v.trim()));
        return { type: 'Vector3', values };
      }
    }
    // Boolean
    if (valueStr === 'true') return true;
    if (valueStr === 'false') return false;

    return valueStr; // Variable name or other
  }

  parseStatement(line) {
    // Simplified statement parsing
    return { raw: line };
  }
}
```

### 4.3 Script Runtime

```javascript
class ScriptRuntime {
  constructor(gameObject, ast) {
    this.gameObject = gameObject;
    this.ast = ast;
    this.variables = {};

    // Initialize variables
    for (const prop of ast.properties) {
      this.variables[prop.name] = this.evaluateValue(prop.value);
    }
    for (const variable of ast.variables) {
      this.variables[variable.name] = this.evaluateValue(variable.value);
    }
  }

  evaluateValue(value) {
    if (typeof value === 'object' && value.type === 'Vector3') {
      return new THREE.Vector3(...value.values);
    }
    return value;
  }

  callFunction(name, ...args) {
    const func = this.ast.functions.find((f) => f.name === name);
    if (!func) return;

    // Create a local scope
    const localScope = { ...this.variables };

    // Bind parameters
    func.params.forEach((param, i) => {
      localScope[param] = args[i];
    });

    // Execute the function body
    for (const statement of func.body) {
      this.executeStatement(statement, localScope);
    }
  }

  executeStatement(statement, scope) {
    const line = statement.raw;

    // Parse and execute the statement
    // A more complete interpreter implementation is needed here
    // The simplified version only handles basic statements

    // position = Vector3(...)
    if (line.includes('position =')) {
      const match = line.match(/position\s*=\s*Vector3\(([^)]+)\)/);
      if (match) {
        const values = match[1].split(',').map((v) => this.evaluateExpression(v.trim(), scope));
        this.gameObject.position.set(...values);
      }
    }

    // move_forward(...)
    if (line.includes('move_forward(')) {
      const match = line.match(/move_forward\(([^)]+)\)/);
      if (match) {
        const distance = this.evaluateExpression(match[1], scope);
        const forward = new THREE.Vector3(0, 0, -1);
        forward.applyQuaternion(this.gameObject.quaternion);
        this.gameObject.position.add(forward.multiplyScalar(distance));
      }
    }

    // print(...)
    if (line.includes('print(')) {
      const match = line.match(/print\(([^)]+)\)/);
      if (match) {
        console.log(this.evaluateExpression(match[1], scope));
      }
    }
  }

  evaluateExpression(expr, scope) {
    expr = expr.trim();

    // Number
    if (/^-?\d+(\.\d+)?$/.test(expr)) {
      return parseFloat(expr);
    }

    // Variable
    if (scope[expr] !== undefined) {
      return scope[expr];
    }

    // Simple multiplication (speed * delta)
    if (expr.includes('*')) {
      const parts = expr.split('*').map((p) => this.evaluateExpression(p.trim(), scope));
      return parts.reduce((a, b) => a * b, 1);
    }

    return expr;
  }
}
```
---

## 4.5 Level 4: JavaScript Script System

### 5.1 Script Component Structure

```javascript
// User-written JavaScript script
class PlayerController extends ScriptComponent {
  // Properties displayed in the Inspector
  static properties = {
    speed: { type: 'number', default: 5, min: 0, max: 20 },
    jumpForce: { type: 'number', default: 10 },
    mouseSensitivity: { type: 'number', default: 0.1 },
  };

  // Initialization
  start() {
    this.velocity = new THREE.Vector3();
    this.isGrounded = false;

    // Get references to other components
    this.rigidbody = this.getComponent('Rigidbody');
    this.camera = this.findObjectByName('MainCamera');
  }

  // Update every frame
  update(deltaTime) {
    this.handleMovement(deltaTime);
    this.handleJump();
    this.handleMouseLook();
  }

  handleMovement(deltaTime) {
    const input = this.engine.input;
    const moveDir = new THREE.Vector3();

    if (input.isKeyDown('W')) moveDir.z -= 1;
    if (input.isKeyDown('S')) moveDir.z += 1;
    if (input.isKeyDown('A')) moveDir.x -= 1;
    if (input.isKeyDown('D')) moveDir.x += 1;

    if (moveDir.length() > 0) {
      moveDir.normalize();
      moveDir.applyQuaternion(this.gameObject.quaternion);
      this.gameObject.position.add(moveDir.multiplyScalar(this.speed * deltaTime));
    }
  }

  handleJump() {
    const input = this.engine.input;

    if (input.isKeyJustPressed('Space') && this.isGrounded) {
      this.velocity.y = this.jumpForce;
      this.isGrounded = false;
    }
  }

  handleMouseLook() {
    const input = this.engine.input;
    const mouseDelta = input.getMouseDelta();

    this.gameObject.rotation.y -= mouseDelta.x * this.mouseSensitivity;
  }

  // Collision callback
  onCollisionEnter(other) {
    if (other.hasTag('Ground')) {
      this.isGrounded = true;
    }
  }

  // Trigger callback
  onTriggerEnter(other) {
    if (other.hasTag('Coin')) {
      other.destroy();
      this.engine.emit('coinCollected');
    }
  }
}
```

### 5.2 Script Loading System

```javascript
class ScriptLoader {
  constructor(engine) {
    this.engine = engine;
    this.loadedScripts = new Map();
  }

  // Load a script from text
  loadFromSource(source, className) {
    try {
      // Create a safe execution environment
      const sandbox = this.createSandbox();

      // Execute the script
      const script = new Function(
        'THREE',
        'GameObject',
        'Component',
        'Vector3',
        'Input',
        'Time',
        `${source}\n return ${className};`
      )(
        sandbox.THREE,
        sandbox.GameObject,
        sandbox.Component,
        sandbox.Vector3,
        sandbox.Input,
        sandbox.Time
      );

      this.loadedScripts.set(className, script);
      return script;
    } catch (error) {
      console.error(`Script failed to load: ${error.message}`);
      return null;
    }
  }

  // Create a sandbox environment
  createSandbox() {
    return {
      THREE: THREE,
      GameObject: GameObject,
      Component: Component,
      Vector3: THREE.Vector3,
      Input: this.engine.input.createProxy(),
      Time: {
        deltaTime: () => this.engine.deltaTime,
        time: () => this.engine.time,
      },
    };
  }

  // Instantiate a script component
  instantiate(className, gameObject, config = {}) {
    const ScriptClass = this.loadedScripts.get(className);
    if (!ScriptClass) {
      console.error(`Script not found: ${className}`);
      return null;
    }

    const instance = new ScriptClass(gameObject, config);
    return instance;
  }
}
```

---

## 4.6 Event System Design

### 6.1 Event Manager

```javascript
class EventManager {
  constructor() {
    this.listeners = new Map();
  }

  // Subscribe to an event
  on(eventName, callback, context = null) {
    if (!this.listeners.has(eventName)) {
      this.listeners.set(eventName, []);
    }

    this.listeners.get(eventName).push({
      callback,
      context,
      once: false,
    });
  }

  // Subscribe to a one-time event
  once(eventName, callback, context = null) {
    if (!this.listeners.has(eventName)) {
      this.listeners.set(eventName, []);
    }

    this.listeners.get(eventName).push({
      callback,
      context,
      once: true,
    });
  }

  // Unsubscribe
  off(eventName, callback) {
    if (!this.listeners.has(eventName)) return;

    const listeners = this.listeners.get(eventName);
    const index = listeners.findIndex((l) => l.callback === callback);

    if (index !== -1) {
      listeners.splice(index, 1);
    }
  }

  // Emit an event
  emit(eventName, ...args) {
    if (!this.listeners.has(eventName)) return;

    const listeners = this.listeners.get(eventName);
    const toRemove = [];

    for (const listener of listeners) {
      if (listener.context) {
        listener.callback.call(listener.context, ...args);
      } else {
        listener.callback(...args);
      }

      if (listener.once) {
        toRemove.push(listener);
      }
    }

    // Remove one-time listeners
    for (const listener of toRemove) {
      listeners.splice(listeners.indexOf(listener), 1);
    }
  }
}
```

### 6.2 Predefined Events

```javascript
// Built-in engine events
const EngineEvents = {
  // Lifecycle events
  GAME_START: 'game:start',
  GAME_PAUSE: 'game:pause',
  GAME_RESUME: 'game:resume',
  GAME_STOP: 'game:stop',

  // Scene events
  SCENE_LOADED: 'scene:loaded',
  SCENE_UNLOADED: 'scene:unloaded',
  OBJECT_CREATED: 'object:created',
  OBJECT_DESTROYED: 'object:destroyed',

  // Physics events
  COLLISION_ENTER: 'physics:collisionEnter',
  COLLISION_EXIT: 'physics:collisionExit',
  TRIGGER_ENTER: 'physics:triggerEnter',
  TRIGGER_EXIT: 'physics:triggerExit',

  // Input events
  KEY_DOWN: 'input:keyDown',
  KEY_UP: 'input:keyUp',
  MOUSE_DOWN: 'input:mouseDown',
  MOUSE_UP: 'input:mouseUp',
  MOUSE_MOVE: 'input:mouseMove',

  // Custom events
  CUSTOM: 'custom',
};
```

---

## 4.7 Inspector Panel Integration

### 7.1 Property Editor Component

```jsx
// Component editing section in InspectorPanel.jsx
function ComponentEditor({ component, onUpdate }) {
  const properties = component.constructor.properties || [];

  return (
    <div className="component-editor">
      <div className="component-header">
        <span className="component-icon">{component.constructor.icon}</span>
        <span className="component-name">{component.constructor.displayName}</span>
        <button className="remove-btn" onClick={() => onRemove(component)}>
          ×
        </button>
      </div>

      <div className="component-properties">
        {properties.map((prop) => (
          <PropertyField
            key={prop.name}
            property={prop}
            value={component[prop.name]}
            onChange={(value) => onUpdate(component, prop.name, value)}
          />
        ))}
      </div>
    </div>
  );
}

function PropertyField({ property, value, onChange }) {
  switch (property.type) {
    case 'number':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <input
            type="number"
            value={value}
            min={property.min}
            max={property.max}
            step={property.step || 1}
            onChange={(e) => onChange(parseFloat(e.target.value))}
          />
        </div>
      );

    case 'vector3':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <div className="vector-inputs">
            <input
              type="number"
              value={value[0]}
              step="0.1"
              onChange={(e) => onChange([parseFloat(e.target.value), value[1], value[2]])}
            />
            <input
              type="number"
              value={value[1]}
              step="0.1"
              onChange={(e) => onChange([value[0], parseFloat(e.target.value), value[2]])}
            />
            <input
              type="number"
              value={value[2]}
              step="0.1"
              onChange={(e) => onChange([value[0], value[1], parseFloat(e.target.value)])}
            />
          </div>
        </div>
      );

    case 'boolean':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <input type="checkbox" checked={value} onChange={(e) => onChange(e.target.checked)} />
        </div>
      );

    case 'color':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <input type="color" value={value} onChange={(e) => onChange(e.target.value)} />
        </div>
      );

    case 'key':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <KeyInput value={value} onChange={onChange} />
        </div>
      );

    case 'gameObject':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <GameObjectSelector value={value} onChange={onChange} />
        </div>
      );

    case 'event':
      return (
        <div className="property-row">
          <label>{property.label}</label>
          <EventEditor value={value} onChange={onChange} />
        </div>
      );

    default:
      return null;
  }
}
```

### 7.2 Add Component Panel

```jsx
function AddComponentPanel({ onAdd, onClose }) {
  const categories = ComponentRegistry.getAllCategories();
  const [selectedCategory, setSelectedCategory] = useState(categories[0]);

  return (
    <div className="add-component-panel">
      <div className="panel-header">
        <h3>Add Component</h3>
        <button onClick={onClose}>×</button>
      </div>

      <div className="category-tabs">
        {categories.map((cat) => (
          <button
            key={cat}
            className={cat === selectedCategory ? 'active' : ''}
            onClick={() => setSelectedCategory(cat)}
          >
            {cat}
          </button>
        ))}
      </div>

      <div className="component-list">
        {ComponentRegistry.getByCategory(selectedCategory).map((comp) => (
          <div key={comp.name} className="component-item" onClick={() => onAdd(comp.name)}>
            <span className="icon">{comp.icon}</span>
            <span className="name">{comp.displayName}</span>
            <span className="description">{comp.description || ''}</span>
          </div>
        ))}
      </div>
    </div>
  );
}
```
---

## 4.8 Data Serialization

### 8.1 Scene Save Format

```javascript
// Scene data structure
const sceneData = {
  version: '1.0',
  name: 'MyScene',

  // GameObject list
  objects: [
    {
      id: 'obj-1',
      name: 'Player',
      tags: ['Player'],

      // Transform
      transform: {
        position: [0, 1, 0],
        rotation: [0, 0, 0],
        scale: [1, 1, 1],
      },

      // Rendering
      mesh: {
        type: 'cube', // or "sphere", "plane", "model:uuid"
        material: {
          color: '#4a90d9',
          metalness: 0.3,
          roughness: 0.7,
        },
      },

      // Components
      components: [
        {
          type: 'KeyboardMovement',
          config: {
            forwardKey: 'W',
            backwardKey: 'S',
            leftKey: 'A',
            rightKey: 'D',
            speed: 5,
          },
        },
        {
          type: 'JumpOnKey',
          config: {
            jumpKey: 'Space',
            jumpForce: 10,
            doubleJump: true,
          },
        },
      ],

      // Block programs
      blockPrograms: [
        {
          id: 'bp-1',
          name: 'Collect Coins',
          blocks: [
            { id: 'b1', type: 'OnTriggerEnter', config: { targetTag: 'Coin' }, next: 'b2' },
            { id: 'b2', type: 'DestroyObject', config: { target: 'other' }, next: 'b3' },
            { id: 'b3', type: 'PlaySound', config: { sound: 'coin.mp3' }, next: null },
          ],
        },
      ],

      // Child objects
      children: [],
    },
  ],

  // Asset references
  assets: [
    { id: 'asset-1', type: 'model', path: 'models/character.glb' },
    { id: 'asset-2', type: 'audio', path: 'sounds/jump.mp3' },
  ],
};
```

### 8.2 Export to Runtime Format

```javascript
class SceneExporter {
  export(scene) {
    const runtimeScene = {
      objects: [],
    };

    for (const obj of scene.objects) {
      const runtimeObj = {
        id: obj.id,
        transform: obj.transform,
        mesh: obj.mesh,
        scripts: [],
      };

      // Convert components to runtime scripts
      for (const comp of obj.components) {
        runtimeObj.scripts.push({
          type: 'component',
          name: comp.type,
          config: comp.config,
        });
      }

      // Convert block programs to runtime scripts
      for (const program of obj.blockPrograms) {
        runtimeObj.scripts.push({
          type: 'blocks',
          program: program,
        });
      }

      runtimeScene.objects.push(runtimeObj);
    }

    return JSON.stringify(runtimeScene, null, 2);
  }
}
```

---

## 4.9 Implementation Priority

### Phase 1 (MVP)

1. ✅ Component base class and registration system
2. ✅ Basic preset components (movement, rotation, jumping)
3. ✅ Inspector panel component editing
4. ✅ Event system basics

### Phase 2

1. Block programming visual editor
2. Block execution engine
3. More preset components

### Phase 3

1. Simplified script parser
2. Script runtime
3. Script editor UI

### Phase 4

1. JavaScript script support
2. Script hot reload
3. Debugging tools

---

## 4.10 Summary

This scripting system uses a layered design, from zero-code preset components to full JavaScript support, meeting the needs of users at different levels:

| Level   | Target Users    | Learning Cost | Flexibility |
| ------- | --------------- | ------------- | ----------- |
| Level 1 | Complete beginners | None          | Low         |
| Level 2 | Beginners       | Low           | Medium      |
| Level 3 | Advanced users  | Medium        | High        |
| Level 4 | Professional developers | High    | Full        |

It is recommended to start implementing from Level 1 and expand upward step by step, allowing users to transition naturally to higher levels as their skills improve.
---
