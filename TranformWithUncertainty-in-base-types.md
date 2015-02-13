### Migration of the TranformWithUncertainty (TWU) from slam envire to base types.

1. Move envire TWU to a more compact representation based on 6d axis+vector instead of matrix transform.
2. Add frame names. Probably with the same name source/target but with a proper meaning to allow kinematics chains/tree (useful for envire and manipulators)
3. Having TWU we cloud get rid of base/Pose and then TWU can be use by RBS to get the position and orientation. Methods setPose() and getPose() of RBS. It will make things easier in the future.
4. Adapt the transformer to work with TWU and since point 3 is already in RBS it will be simpler since RBS getPose() could return a TWU and therefore being the method interface between RBS and transformer (using TWU as data-type).
5. Update documentation in rock-robotics.org

Each point can be a new pull request.
