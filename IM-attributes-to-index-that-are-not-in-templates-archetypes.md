    COMPOSITION.composer <PARTY_IDENTIFIED> // need to index to search by composer as a filter param on queries, similar to this is the audit committer indexed as doctor_proxy
    COMPOSITION.context.setting <DV_CODED_TEXT>
    INSTRUCTION.narrative <DV_TEXT>
    INSTRUCTION.expiry_time <DV_DATE_TIME>
    ACTIVITY.timing <DV_PARSABLE>
    ACTIVITY.action_archetype_id <String> // this is on archetypes but needs to be indexed
    ACTION.time <DV_DATE_TIME> // this is indexed if the instances has the @xsi:type declared
    ACTION.ism_transition <ISM_TRANSITION>
    ISM_TRANSITION.current_state <DV_CODED_TEXT> // this will be indexed because of ^
    ISM_TRANSITION.transition <DV_CODED_TEXT>
    ISM_TRANSITION.careflow_step <DV_CODED_TEXT>
    HISTORY.origin <DV_DATE_TIME>
    HISTORY.period <DV_DURATION>
    HISTORY.duration <DV_DURATION>
    EVENT.time <DV_DATE_TIME>
    INTERVAL_EVENT.width <DV_DURATION>
    INTERVAL_EVENT.sample_count <Integer>
    INTERVAL_EVENT.math_function <DV_CODED_TEXT>
    ELEMENT.null_flavour <DV_CODED_TEXT>