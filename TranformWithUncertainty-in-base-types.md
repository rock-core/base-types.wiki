### Migration of the TranformWithUncertainty (TWU) from slam envire to base types.

1. Move envire TWU to a more compact representation based on 6d axis+vector instead of matrix transform.
1a. create both base::Transform, base::TransformWithUncertainty and the corresponding samples types (especially if we want to get rid of Pose).
_jakob: Note that base::Transform is a typedef for Eigen::Isometry3 (so a matrix), having Transform and TWU different seems not so good_
2. Add frame names. Probably with the same name source/target but with a proper meaning to allow kinematics chains/tree (useful for envire and manipulators)
   - For that, we can consider the choice of building a vector-based type instead of single types, especially if the goal is to represent kinematic trees. I.e. having a type modelled after base::samples::Joints, that contains a vector of sources, targets and transforms instead of placing the source/target in the transform itself.
   - having the frames embedded in the type sucks badly for things like trajectories (since, in this case, all points have the same source and target frames)
   - _jakob: I fully agree here. I also prefer having the frame definition separate. But this smells like refactoring a lot._
   - _sylvain: yes, it does. The point I am trying to make here is that if you want to try and phase out RBS we *are* refactoring a lot. Phasing out RBS is either going to be a lot of pain for a short period of time (get a proper migration path) or small pains for a long long time (just doing it)_

3. Having TWU we coud get rid of base/Pose and then TWU can be use by RBS to get the position and orientation. Methods setPose() and getPose() of RBS. It will make things easier in the future.
4. Adapt the transformer to work with TWU and since point 3 is already in RBS it will be simpler since RBS getPose() could return a TWU and therefore being the method interface between RBS and transformer (using TWU as data-type).
_jakob: I think adapting the transformer is the least of the problems._ _sylvain: agreed_
5. Update documentation in rock-robotics.org

Each point can be a new pull request.

### Open Questions

 - how do we deprecate RBS in the cases where Transform should be used, and Pose ? At the orogen level, we still can't make connections between separate types, which means that most device/components would have to accept and produce both RBS and Transform for a while. How long ?
_javi: to me the migration is the following. In case the existing component fill a whole RBS, then it should keep using RBS. In case the existing component is using RBS but only using the pose, then it should migrate to TWU. Regarding integration with the transformer, the bullet 4 written above should apply._ _sylvain: by doing so, you are envisioning a system where half the components (the RBS producers) won't be able to feed data to the other half (the TWU consumers)_
 - what do we tell users ? Which type should they use in which condition (noting that one cannot connect a RBS port with a TWU port)
_javi:  In case the component has a full state vector information to port out (i.e: velocity and angular velocity) then use a RBS. Otherwise, port out information using TWU._ _sylvain: you don't address the main issue. A RBS producer cannot feed data to a TWU consumer !_