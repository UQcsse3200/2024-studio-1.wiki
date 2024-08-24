# Overview of projectiles
The projectile in the game will be the main form of damage within the game, and will be launched from the players position and travel linearly until either a structure or entity is hit.

# Projectile Generation
To generate a projectile it involves 2 separate functions; a projectile factory and projectile configuration.

## Projectile Factory
The projectile factory creates the instance of the projectile by applying components as seen below:
  
    public Entity createProjectile(ProjectileConfig stats, Vector2 position, Vector2 direction) {
        Entity projectile =
                new Entity()
                        .addComponent(new PhysicsComponent())
                        .addComponent(new ColliderComponent())
                        .addComponent(new HitboxComponent().setLayer(stats.Layer))
                        .addComponent(new CombatStatsComponent(stats.health, stats.baseAttack))
                        .addComponent(new ProjectileAttackComponent(direction, stats.speed))
                        .addComponent(new PhysicsMovementComponent())
                        .addComponent(new TextureRenderComponent(stats.projectileTexturePath));


        projectile.setPosition(position);
        PhysicsUtils.setScaledCollider(projectile, stats.scaleX, stats.scaleY);
        projectile.getComponent(ColliderComponent.class).setDensity(1.5f);
        projectile.getComponent(TextureRenderComponent.class).scaleEntity();


        return projectile;
    }

For example the HitboxComponent generates the size in space that the projectile will occupy so if an entity enters this zone it registers a collision. Now this instantiates the projectile but it doesn't assign any values, that is what the projectile configuration function is designed to do.

## Projectile Configuration
The projectile configuration is what assigns all values for any component associated with the projectile including the speed, position on the screen, texture rendered.

    public class ProjectileConfig extends BaseEntityConfig{
        public Vector2 speed =  new Vector2(3f, 3f);
        public float scaleX = 0.6f;
        public float scaleY = 0.3f;
        public String projectileTexturePath = "image.png";
        public short Layer = PhysicsLayer.PLAYER;
        public int weaponID = 0;

    }
The reason why the configuration and generation are separated this way is to but able to adjust all values because if there is an item that increases the hitbox of the projectile you would have to create a new factory to include this instead its possible to change the value in the configuration.
