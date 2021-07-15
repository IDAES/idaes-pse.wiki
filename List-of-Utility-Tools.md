This list is intended to be a starting point for documenting useful supporting tools for developers and users of Pyomo and IDAES related modeling tools. It is hoped that by informing developers and users of the available tools, duplication of effort (and proliferation of similar tools) can be avoided.

# Pyomo

# IDAES


* convergence
* core/util
    * config - validation methods for `ConfigDicts`
    * constants - class containing definitions of common physical constants with units
    * dyn_utils - tools for working with time indexed IDAES models
        * get_activity_dict - map activated and deactivated Blocks and Constraints in model
        * get_fixed_dict - map fixed and unfixed Vars in model
        * deactivate_model_at - deactivate Blocks and Constraints at specified index
        * deactivate_constraint_unindexed_by - deactivate all Constraints which are not indexed by given Set
        * fix_vars_unindexed_by - fix all Vars which are not indexed by given Set
        * get_location_of_coordinate_set - For a SetProduct and some 1-dimensional coordinate set of that SetProduct, returns the location of an index of the coordinate set within the index of the setproduct.
        * get_index_of_set- For some data object of an indexed component, gets the value of the index corresponding to given 1-dimensional Pyomo set.

# Proteus/Lib / NAWI-AML

# DISPATCHES

# Other Useful Tools