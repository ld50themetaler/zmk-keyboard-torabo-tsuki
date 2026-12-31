if(CONFIG_SHIELD_TORABO_TSUKI_LEFT OR CONFIG_SHIELD_TORABO_TSUKI_RIGHT)
  target_include_directories(app PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)
  target_sources(app PRIVATE
    src/input_processor_trackball_accel.c
    src/studio_ble_prospector_bridge.c
  )
  if(CONFIG_PMW3610)
    target_sources(app PRIVATE src/pmw3610.c)
  endif()
endif()
