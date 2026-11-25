# Jarvis V1.3
Apple Test Build
name: JARVIS
options:
  bundleIdPrefix: de.jarvis
  deploymentTarget:
    iOS: "17.0"
settings:
  base:
    SWIFT_VERSION: "5.9"
    TARGETED_DEVICE_FAMILY: "2"
    IPHONEOS_DEPLOYMENT_TARGET: "17.0"
targets:
  JARVIS:
    type: application
    platform: iOS
    sources:
      - path: JARVIS/Sources
    settings:
      base:
        PRODUCT_BUNDLE_IDENTIFIER: de.jarvis.ipad
        PRODUCT_NAME: JARVIS
        INFOPLIST_KEY_CFBundleDisplayName: JARVIS
        INFOPLIST_KEY_UIApplicationSceneManifest_Generation: YES
        INFOPLIST_KEY_UILaunchScreen_Generation: YES
        INFOPLIST_KEY_UIRequiresFullScreen: NO
        GENERATE_INFOPLIST_FILE: YES
        SUPPORTS_MACCATALYST: NO
        SWIFT_EMIT_LOC_STRINGS: YES
