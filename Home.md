Lista alarmów, Lista ostrzeżeń, Lista informacji:

![image](https://user-images.githubusercontent.com/95655881/185225715-1ac12ed1-9359-4917-90cc-d6c3d0c52eed.png)

yaml z dashboardu:

`type: custom:button-card
template: komunikaty
entity: input_select.alarmy
variables:
  nazwa: Lista alarmów
  kolor: red
`
***

kod z button_card_templates
`
button_card_templates:
  komunikaty:
    type: custom:button-card
    variables:
      nazwa: null
      ikona: null
      kolor: null
    entity: '[[[ return entity.entity_id ]]]'
    name: '[[[ return variables.nazwa ]]]'
    tap_action:
      action: more-info
    double_tap_action:
      action: more-info
    hold_action:
      action: more-info
    custom_fields:
      sensor_1: |
        [[[
         return `${states[entity.entity_id].attributes.options}`
        ]]]
    styles:
      card:
        - padding: 5px 15px
      icon:
        - width: 20%
        - color: '[[[ return variables.kolor ]]]'
      name:
        - color: '[[[ return variables.kolor ]]]'
        - font-weight: bold
        - padding: 5px 0px 1px 0px
        - justify-self: start
        - font-size: 130%
        - padding-left: 10px
      grid:
        - grid-template-areas: '"n i" "sensor_1 sensor_1" '
        - grid-template-columns: 1fr 1fr
      custom_fields:
        sensor_1:
          - white-space: pre-line
          - text-align: start
          - padding-bottom: 2%`
> 