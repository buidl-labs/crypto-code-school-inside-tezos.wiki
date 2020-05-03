```python
# with sun_light concept
import smartpy as sp

class Plant(sp.Contract):
    def __init__(self, owner):
        self.init(owner = owner, dead = False, bullet_seed = 5, kills = 0, sun_light = 100)
    
    
    # shoot ball to kill zombies
    # with verify
    @sp.entry_point
    def shoot_to_kill_1(self, params):
        # only allow owner to shoot
        sp.verify(self.data.owner == sp.sender)
        # make sure that plant is not dead
        sp.verify(self.data.dead == False)
        # decrease bullet seed by one
        self.data.bullet_seed -= 1
        # increase kill by one
        self.data.kills += 1
        # for every kill increase sun light by 100
        self.data.sun_light += 100
    
    # shoot ball to kill zombies
    # with if/else
    @sp.entry_point
    def shoot_to_kill_2(self, params):
        # only allow owner to shoot
        sp.if self.data.owner == sp.sender:
            # decrease bullet seed by one
            self.data.bullet_seed -= 1
            # increase kill by one
            self.data.kills += 1
            # for every kill increase sun light by 100
            self.data.sun_light += 100
        sp.else:
            pass
    
    # buy bullet seeds
    @sp.entry_point
    def buy_bullet_seeds(self):
        # only allow owner to buy bullet seeds
        sp.verify(self.data.owner == sp.sender)
        # shop owner address
        show_owner = sp.address("tz1YtuZ4vhzzn7ssCt93Put8U9UJDdasdci4")
        # check that amount equals bullet_seeds price
        sp.verify(sp.amount == sp.mutez(500))
        # send amount to shop owner
        sp.send(show_owner, sp.amount)
        # increase sun_light by 500
        self.data.sun_light += 500
        
    
        

@sp.add_test(name = "Plant")
def test():
    owner = sp.address("tz1YtuZ4vhzzn7ssCt93Put8U9UJDdvCXci4")
    c1 = Plant(owner)
    scenario = sp.test_scenario()
    scenario += c1
    scenario += c1.shoot_to_kill_1().run(sender = owner)
    scenario += c1.shoot_to_kill_2().run(sender = owner)
    scenario += c1.buy_bullet_seeds().run(sender = owner, amount = sp.mutez(500))
```