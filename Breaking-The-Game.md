# Breaking the game

In a normal game play, your player instance has references to all the other things in the world.
This leaves a **giant** backdoor to hack, that allows you to do stuff like this:

* Put every ``zombie.life`` to 0, effectively killing all zombies with just your thought.
* Add 300 clones of you to the map (maybe you were some kind of replicant).
* Replace every zombie's ``next_step`` function with a custom made, and make them obey you.
* Increase your weapon range and damage.
* Teleport to any locations.
* etc..

If you want a real survival challenge, just don't modify anything in ``things``, and don't modify
your ``self.life`` or ``self.position`` (neither your weapon properties).

If you like a mind control challenge, use all that and create an army of coordinated zombies that
write your player's name in the map by moving boxes.

**Either way, the point is to have fun programming :)**

And finally, the game features an advanced isolation mechanism based on `Docker <http://docker.io>`_,
which you could use to effectively forbade any of those hacks in the scenario of some public competence
or if you are running "untrusted" code.