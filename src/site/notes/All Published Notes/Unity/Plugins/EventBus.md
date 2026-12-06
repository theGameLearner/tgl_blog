---
{"dg-publish":true,"permalink":"/all-published-notes/unity/plugins/event-bus/"}
---

created: 2026-09-15
updated: 2026-09-16

link: https://github.com/tglGames-Plugins/tgl-event-bus
# Event Bus
A simple Event Bus with Channel support to use in Unity applications.

### Limitation
Known Limitations:
- The Events are fire and forget, so we do not throw error if there are no listeners for the events being raised.


### Aim
A simple Event Bus plugin for Unity.  
Should be able to create custom events and channels for each of these custom events, then new events are created that follow the channels and treat the channel as a stand alone event bus.
We can choose to either use event bus with Channels or event bus with event binders and listeners.

Can later be improved into a MessageBus or we can add a message bus in same package later.
- *Primary Scope*: **Cross-Process / Distributed**: Can send data between threads, microservices, or networks.
- *Communication Style*: **Multi-Pattern**: Sub, Point-to-Point (Queues), Request-Response (RPC), and Command routing.
- *Payload Nature*: **Commands & Messages**: Can be Events, Commands ("Do X"), or Queries ("Get Y").
- *Reliability & Persistence*: Supports queuing, persistence, retries, and dead-letter channels for guaranteed delivery.
- *Coupling*: Low temporal coupling (producer can push a message even if the consumer is offline).

### How to Use  
#### Channels Based Event Bus  
To use the package, you can follow the steps:  
- Channel Based  
  - Create a Interface which will be base for all your events, for e.g., `IAudioEventBase`    
  - Create a Channel `AudioModuleEventChannel` on which all events of type `IAudioEventBase` will be published and subscribed to.  
  - Now, we can define events like `PlayAudioEvent` which will be published and subscribed for in Channel `AudioModuleEventChannel`  
  - This event `PlayAudioEvent` can now be used as seen in  `TestHandlerWithChannels` and `TestRaisingChannelBasedEvents`  
- Binder Based  
  - Create a Interface which will be base for all your events, for e.g., `ICombatEventBase` which should be a child of `IBinderBasedEvent`  
  - Create a few child classes of the base which will be used for binders, for e.g., `IHandToHandCombatEventBase`  
  - Crate a channel `CombatChannel` which defines `RaiserListenerHandler` variables for the derived or concrete classes, for e.g., `CombatChannel`  
  - Now, when someone wants to raise or trigger events of the concrete types, we call `Raise()` method of the `RaiserListenerHandler` variable, for e.g., `PlayerMelee.__handToHand.Raise()`  
  - We can also listen for these events using the `Subscribe()` and `Unsubscribe()` methods of the `RaiserListenerHandler` variable, for e.g., `PunchFXReceiver.__handToHandListener.Subscribe()`







---

[^1]: 
[^2]: 

