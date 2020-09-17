For example, you want to overwrite the SemiStatic helper method `entry_title` create the following file in your main app:

    # /app/helpers/semi_static/site_helper_extensions.rb

    module SemiStatic
      module SiteHelperExtensions
   
        include SemiStatic::SiteHelper
  
        def entry_title((e, linked = false, h_tag = :h1, h_sub_tag = :h2)
          '<h1>This is the title for every Entry</h1>'.html_safe
        end
      end 
    end

You can also add your own methods that will be called within the SemiStatic namespace, for example by your custom views (partials). 

To load the new helper file create an initializer:

    # /config/initializers/load_semi_static_helper_extensions.rb
    
    ActiveSupport.on_load :action_controller do
      helper SemiStatic::SiteHelperExtensions
    end

